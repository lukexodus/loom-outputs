## When Media Effects Grow Large

### Advance Organizer

**Where this sits.** You have seen influence campaigns up close, then seen why their effects are often limited. This unit answers what follows: **under what conditions can a message move many people, and how high can the effect realistically go?**

Three ideas you already have:

- **One broadcast, opposite effects:** the same message can attract one audience and repel another, depending on what each already believes.
- **Reinforce, activate, rarely convert:** media more often strengthen or switch on an existing leaning than flip it.
- **Natural experiment:** when something outside people's choice decides who receives a channel, comparing the two groups helps isolate its effect.

**The problem this solves.** A viral campaign or a state's messaging push arrives with a huge view count. You need to say what it can plausibly do, without assuming either "everyone will be brainwashed" or "none of this matters."

> [!question] Entry Prediction  
> Which campaign will probably get more people to **do** something new?
>
> - **A:** 10 million views, from a little-known account, urging committed supporters of one party to vote for the other.
> - **B:** 50,000 views, from respected neighbors, urging people who already like a local park to vote in a little-noticed ballot on funding it. (A *ballot measure* is a yes/no question that voters decide directly.)
>
> Commit to A or B and write one reason.

> [!check]- Answer & Why  
> **Most likely B.** A has far more reach, but it asks people to reverse a firm position, and the sender has earned no trust. B asks people to act on a leaning they already have, through a sender they believe, on a question with little competing noise. Reach limits how many people *could* be affected. It does not tell you how many are *movable*.

### Intuition to Formalism (Concreteness Fading)

#### Concrete 1: A media business that could not buy willingness

Quibi was a paid short-video app. It raised $1.75 billion and shut down just six months after its early April 2020 launch, having struggled to find customers. [cbc](https://www.cbc.ca/lite/story/1.5771914)[CBS News](https://www.cbsnews.com/news/quibi-shutting-down)

Money bought content and publicity. It did not create a large group ready to pay while many free video apps competed for the same minutes. The pandemic and product choices also plausibly mattered, so this one case cannot isolate a cause. [Inference]

#### Concrete 2: A campaign that mostly reached the like-minded

The Internet Research Agency (IRA) was the Russian-linked operation that posed as ordinary Americans online. A study of Twitter in 2016 found that 1% of users received 70% of exposures, and that exposure was concentrated among strong Republicans. The researchers found no measurable changes in attitudes or voting behavior among those exposed. [mediawell.ssrc.org](https://mediawell.ssrc.org/?p=74557)[idw-online](https://idw-online.de/en/news807717)

This covers one platform and what the study could measure. It does not show that the whole operation had no effect of any kind.

#### Concrete 3: The same radio, different results

In Germany before 1933, some places could receive radio well and others could not. This worked as a natural experiment.

- While radio news leaned against the Nazis, radio significantly reduced the Nazi vote share. [cepr](https://cepr.org/active/publications/discussion_papers/dp.php?dpno=9453)
- After the Nazis took control of it, that gain for their opponents was fully undone in one month. [cepr](https://cepr.org/active/publications/discussion_papers/dp.php?dpno=9453)
- Their anti-Jewish (antisemitic) broadcasts worked best where antisemitism was historically high, and had a negative effect where it was historically low. [papers.ssrn.com](https://papers.ssrn.com/abstract=2242446)

Radio could matter a great deal. Control of the station still did not make every listener respond the same way.

#### Representational: Line up the conditions

| Case | Rival information | Audience's starting point | Messenger | What happened |
| --- | --- | --- | --- | --- |
| Quibi | Many competing apps | Little demand to pay [Inference] | A new brand | Too few customers |
| IRA on Twitter | Many other sources | Mostly already leaning | Disguised accounts | No measurable change |
| Nazi radio, high-antisemitism areas | Station controlled by the regime | Receptive | State radio | Stronger effect |
| Nazi radio, low-antisemitism areas | Station controlled by the regime | Resistant | State radio | Effect ran backward |

#### Four new ideas

| Idea | Plain meaning | Test question |
| --- | --- | --- |
| **Information monopoly** | The audience has no practical rival source on this question | "Can they easily hear otherwise, or check for themselves?" |
| **Weakly held issue** | This audience has little prior opinion or stake | "Would they struggle to say where they stand?" |
| **Trusted messenger** | A sender this audience already believes on this topic | "Would *they* take this person's word?" |
| **Mobilizing the already willing** | Getting people who already lean your way to act | "Is the ask a next step, or a reversal?" |

#### Abstract: The rule

> **The ceiling depends on how many reached people are movable. Missing rivals and trusted senders can raise it. Firm opposition caps it.**

```mermaid
flowchart TD
    A["Name the target audience<br/>and the outcome wanted"] --> B{"Did the message<br/>reach them?"}
    B -- "No" --> Z["Ceiling: about zero"]
    B -- "Yes" --> C{"Where do they start<br/>on this issue?"}
    C -- "Firmly opposed" --> D["Conversion: near zero<br/>Backlash possible"]
    C -- "No firm view" --> E["Weakly held issue:<br/>attitude can shift"]
    C -- "Already lean your way" --> F["Already willing:<br/>action can be mobilized"]
    E --> G{"How many boosters?<br/>No rivals / Trusted sender"}
    F --> G
    G -- "Both" --> H["Higher ceiling"]
    G -- "One" --> I["Middle ceiling"]
    G -- "Neither" --> J["Low ceiling"]
```

"Higher," "middle," and "low" describe the share of **movable** people you might shift, not the whole population. This scorecard is a teaching shortcut for ranking situations, not a measured formula. [Inference]

For a hard upper limit, count people:

$$
\text{people moved} \le \text{target people reached} \times \text{share who are movable}
$$

The real result is usually well under this limit.

### First-Principles Mechanism & Misconceptions

#### Why each condition matters

**Information monopoly: nothing pushes back.** With rival sources, a claim meets corrections, counter-claims, and other topics competing for attention. Without them, the audience has less material for doubting it.

- *Boundary:* Personal experience counts as a rival. A broadcast saying shelves are full struggles against an empty shop.
- *Boundary:* Monopoly does not erase predisposition, as the low-antisemitism areas show.

**Weakly held issue: little to overturn.** A firm view gives people reasons to reject a message. A blank or shaky view offers fewer. A large review of US campaign experiments found meaningful persuasion in primary and ballot measure campaigns, where party labels give no cue, but effects that were essentially zero by election day in general elections. (A *primary* picks a party's candidate; a *general election* is the contest between parties.) [escholarship](https://escholarship.org/content/qt103775sx/qt103775sx.pdf?t=qamtj9)

- *Boundary:* Easy to move can also mean easy to move back. Expect decay.

**Trusted messenger: the source gets checked before the claim.** People cannot verify everything, so "who says so?" stands in for checking. Trust belongs to a particular audience on a particular topic.

- *Boundary:* A sender trusted by you may be distrusted by your target.

**Mobilizing the already willing: the hardest step is already done.** You do not need to change what they think, only to prompt action through a reminder, an easy first step, or friends who are doing it.

- *Boundary:* The willing group has a fixed size at any moment, and costly actions still lose people in the views-to-action gap.

#### Worked Example (fictional town)

A town votes on replacing old water pipes. There is no party angle. Supporters mail leaflets signed by a retired water engineer whom residents respect.

| Step | Finding | Why this step matters |
| --- | --- | --- |
| 1. Target and outcome | Voters; a yes vote | Belief, attitude, and behavior can move by different amounts |
| 2. Reach | 20,000 voters read the leaflet | Unreached people cannot be directly moved by it |
| 3. Starting point | 60% have no firm view | Weakly held, so attitudes can shift |
| 4. Upper limit | 20,000 × 0.60 = **12,000** | This caps movable readers; it is not a forecast |
| 5. Rivals | Opponents also mail leaflets | No monopoly, so the effect is pushed down |
| 6. Messenger | Trusted engineer | The effect is pushed up |
| 7. Verdict | **Middle ceiling** | One booster out of two |

**Realistic statement:** "A real shift is possible, probably well below 12,000 people. It may fade, so timing near the vote matters."

#### Faded Example (you finish it)

> [!question] Fictional state broadcaster  
> A government's foreign-language channel argues that a disputed border area belongs to its country. The neighboring audience of 2,000,000 has many news sources and sees the channel as a government mouthpiece. 400,000 are reached. Of those, 10% already sympathize; assume the rest firmly disagree.
>
> 1. How many reached people could be reinforced or mobilized, at most?
> 2. What do you predict for the other reached people?
> 3. How many boosters are present?
> 4. State the ceiling in one sentence.

> [!check]- Answer & Why
>
> 1. $400{,}000 \times 0.10 = 40{,}000$.
> 2. The other 360,000: conversion near zero, with some risk of backlash, because the ask reverses a firm view.
> 3. None. Rivals are plentiful. The channel is distrusted by most of this audience, though some sympathizers may trust it, which would help only within the 40,000.
> 4. "At most it strengthens or stirs some of 40,000 sympathizers, and it may harden opposition among others."
>
> **Why:** the total audience of 2,000,000 is a distraction. The outcome depends on who was reached and where they started.

#### Misconception: "Limited effects means media never matter"

> [!question] Predict  
> A single message raises turnout by well under one percentage point. Is it safe to call that "no effect"?

> [!check]- Answer & Why  
> **No.** A small rate applied to a huge audience can be a large count. In a 2010 Facebook experiment with 61 million users, an election-day message showing friends who had voted produced an estimated 340,000 extra voters. Most came through social spread, and only the closest friends influenced real voting. [Scientific American](https://www.scientificamerican.com/article/facebook-experiment-found-to-boost-us-voter-turnout/)

**Refute.** "Limited" means effects depend on conditions and are often small. It does not mean zero. Small effects can decide close contests, and under favorable conditions effects can be larger.

**Repair.** Replace "Do media matter?" with "**Which people, which outcome, under which conditions, and how many?**"

#### Three related traps

| Trap | What goes wrong | Better model |
| --- | --- | --- |
| "Propaganda is a needle that injects beliefs" | Nazi broadcasts ran backward in resistant places | The effect depends on the listener as well as the sender |
| "A fact-check will reverse a partisan's position" | It can fix a fact while the loyalty stays | Score factual belief and attitude separately |
| "Ranking algorithms alone split the public" | Broadcast media with no ranking can also push groups apart | Ranking is one possible contributor |

On fact-checks: in experiments on Donald Trump's claims, corrections improved factual accuracy, even among supporters, but had no measurable effect on attitudes toward him. Correction still does something useful. It just may not change the vote. [ore.exeter.ac.uk](https://ore.exeter.ac.uk/repository/handle/10871/38020)

On splitting: *polarization* means political camps moving further apart. In Ukraine, where some places could pick up Russian TV and others could not, the channel had its largest impact on strongly pro-Russian voters and was partly counter-effective with some others. The authors suggest that a slanted source in an already divided society can deepen polarization. No feed ranking was needed for that broadcast. [econpapers.repec.org](https://econpapers.repec.org/RePEc:wly:amposc:v:62:y:2018:i:3:p:535-550)[ideas.repec.org](https://ideas.repec.org/a/wly/amposc/v62y2018i3p535-550.html)

### Contrasting Cases

#### Case 1: A trusted messenger on a contested health choice

Researchers bought about $100,000 of YouTube ads showing Donald Trump supporting COVID vaccination, aimed at low-vaccination US counties. They estimated 104,036 additional vaccinations compared with similar counties without the ad. Yet the most heavily pro-Trump counties were unmoved. [haas.berkeley.edu](https://newsroom.haas.berkeley.edu/?p=27225)

A messenger the audience respects could move some hesitant people, which is a partial exception to "opposed means immovable." It did not move everyone. The exact count is uncertain, since statistical confidence depended on the method used. [nber](https://www.nber.org/system/files/working_papers/w29896/revisions/w29896.rev0.pdf)

#### Case 2 (non-example): Huge attention, weak follow-through

In 2012 the *Kony 2012* video, about a Ugandan armed-group leader, drew roughly 100 million views within days. It asked supporters to cover their cities with posters on a set night, and turnout for that night was widely reported as weak.

The video was a major **agenda-setting** success: it made an issue feel important. That does not mean it produced matching **behavior**. Public controversy around the campaign and its founder arose before the poster night, a confounder that stops us from blaming the gap on one cause.

#### Side by side

| Question | Facebook turnout message | Vaccine ad | *Kony 2012* |
| --- | --- | --- | --- |
| Main outcome | Voting | Vaccination | Attention, then street action |
| Key condition | Close friends; a next step | Trusted messenger | Issue new to many viewers |
| Limit | Tiny rate per person | Some groups unmoved | Action cost more than a view |
| Lesson | Small rate, large count | Who speaks matters | Views do not measure action |

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking back, name the two boosters and the two starting positions from which effects can grow. Explain why an information monopoly raises the ceiling, and give one thing it cannot do.

> [!check]- Answer & Why  
> **Boosters:** information monopoly and trusted messenger. **Starting positions:** weakly held issue and already willing.
>
> A monopoly removes competing claims that would give people grounds for doubt. It cannot guarantee that people will overturn a firm predisposition, and it cannot easily override what they experience firsthand.

> [!question] 2. Discrimination  
> Two fictional messages reach 10,000 people each.
>
> - **X:** A respected coach asks team parents, who already support youth sport, to sign up as volunteers.
> - **Y:** The same coach asks firm opponents of a stadium tax to support it.
>
> Which has the higher ceiling, and why does the same messenger not settle it?

> [!check]- Answer & Why  
> **X.** It asks for a next step from willing people. Y asks for a reversal. Trust can raise a ceiling or soften resistance a little, but it does not make a firm opponent equivalent to a willing supporter. The coach's trust on team matters may also not carry over to tax policy.

> [!question] 3. Novel transfer (fictional)  
> A short video says a bakery chain throws away unsold bread instead of donating it. It gets 2 million views. Most viewers had never thought about the chain's food waste. The poster is a stranger. News sites repeat the claim, and the company has not yet replied. The video asks viewers to boycott.
>
> Diagnose (a) why it may have spread, (b) the agenda-setting effect, and (c) the persuasion ceiling.

> [!check]- Answer & Why  
> **(a) Distribution incentives:** platforms earn from attention, so a ranked feed may boost a post that predicts comments and shares. Outrage can produce both. News sites also benefit from a topic already drawing clicks. You would need platform or traffic data to confirm this.
>
> **(b) Agenda-setting:** bakery food waste becomes more salient. News pickup can spread that salience further. This changes what people think about more directly than what they conclude.
>
> **(c) Ceiling:** weakly held, so belief and attitude may shift. Rivals are temporarily scarce, because no reply or evidence is out yet; that is a partial, short-lived gap, not a full monopoly. The messenger has no established trust, though outlets repeating the claim may lend some. The boycott requires changed behavior, so expect far fewer than 2 million participants. A company reply or easy substitutes could change the result: substitutes make boycotting easier, while a credible reply weakens the case for it.
>
> **Why:** views are not unique people, and neither one measures belief or boycott.

> [!question] 4. Spiral link: public diplomacy and the IRA  
> A state wants foreign audiences to trust it. Option 1 is an openly labeled broadcaster that sometimes reports criticism of its own government. Option 2 is a network of disguised accounts pushing praise to people who already agree. Compare their likely persuasion limits.

> [!check]- Answer & Why  
> **Option 1** may build trust slowly, at the price of airing unwelcome facts. This is the credibility trade-off behind soft power. Its reach and effect are not guaranteed, especially against firm views and many rivals.
>
> **Option 2** may reinforce or mobilize sympathizers, but reaching people who already agree offers little conversion. Discovery can damage trust. The IRA study warns against reading campaign activity as proof of attitude change.

### Retention Anchors

**Primitives**

- **Information monopoly:** no practical rival source.
- **Weakly held issue:** little opinion or stake to overturn.
- **Trusted messenger:** believed by *this* audience on *this* topic.
- **Mobilizing the already willing:** turning an existing leaning into action.

**Causal edges**

- Fewer rivals → less pushback → higher possible effect
- Weaker view → less resistance → easier shift, often with decay
- More trust → greater acceptance
- Willing audience + easy next step → more action
- Firm opposing view → low conversion, possible backlash

**Refuted**

- Limited effects ≠ no effects.
- Controlling a channel ≠ controlling every mind.
- Correcting a fact ≠ reversing a loyalty.
- A ranked feed is not the only route to division.
- Views ≠ people persuaded.

**Five-question check:** Who was reached? What outcome is wanted? Where did they start? What rivals exist? Whom do they trust?

### Sources

- [Adena et al., Radio and the Rise of the Nazis (abstract)](https://cepr.org/active/publications/discussion_papers/dp.php?dpno=9453) and [journal listing](https://papers.ssrn.com/abstract=2242446)
- [Peisakhin & Rozenas, Russian Television in Ukraine](https://econpapers.repec.org/RePEc:wly:amposc:v:62:y:2018:i:3:p:535-550)
- [Eady et al., IRA exposure on Twitter](https://dx.doi.org/10.1038/s41467-022-35576-9)
- [Kalla & Broockman, campaign persuasion experiments](https://escholarship.org/content/qt103775sx/qt103775sx.pdf?t=qamtj9)
- [Nyhan et al., fact-checks and candidate attitudes](https://ore.exeter.ac.uk/repository/handle/10871/38020)
- [Larsen et al., vaccine ad experiment summary](https://newsroom.haas.berkeley.edu/?p=27225) and [working paper](https://www.nber.org/system/files/working_papers/w29896/revisions/w29896.rev0.pdf)
- [Scientific American on the Facebook turnout experiment](https://www.scientificamerican.com/article/facebook-experiment-found-to-boost-us-voter-turnout/)
- [CBS News on Quibi's shutdown](https://www.cbsnews.com/news/quibi-shutting-down)
