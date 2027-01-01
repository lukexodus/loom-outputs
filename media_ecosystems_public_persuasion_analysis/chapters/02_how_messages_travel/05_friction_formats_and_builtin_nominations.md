## Friction, Formats, and Built-In Nominations

**[Inference] Label for the whole unit: it contains some unverified material.** Causal explanations that go beyond the sources are marked where they appear. Practice numbers described as "invented" are for arithmetic only and describe no real campaign.

### Advance Organizer

You can already tell whether something is spreading. This unit asks what you could **change** to make it spread more or less.

We need three earlier ideas first, because everything here is built on them:

- **Reproduction number R:** the average number of new participants that each participant brings in.
- **R = 1 threshold:** above 1, each generation is bigger than the last. Below 1, each is smaller.
- **Views-to-action gap:** many people can see something while few do anything about it.

The path is: watch one request change shape, turn it into a small calculation, then test it on real platforms. Three new terms appear along the way: **sharing friction**, **participation format** and **platform affordance**.

> [!question] Entry Prediction  
> Two campaigns back the same charity with the same message.
>
> - **Campaign X:** "Tap share."
> - **Campaign Y:** "Film yourself getting drenched in ice water, and name 3 friends who must do it next."
>
> Which is more likely to keep going for many generations? Write down your choice and your reason.

> [!check]- Answer & Why  
> **Effort alone cannot settle it.** X is easier, which helps. Y asks more of each person, but it hands the request to named people, which can also help. You need to know how many people get asked and what share of them say yes. "X, because it is easier" is a reasonable start that leaves out half of the picture.

### Intuition to Formalism

#### Concrete: one request, three shapes

Maya wants her neighbors to join a park clean-up campaign online. All numbers here are invented.

1. **Long video:** "Film a 3-minute speech about why parks matter." About 100 people see each post, and few bother to film their own.
2. **Short clip:** "Film 10 seconds of you picking up one piece of litter." The same 100 see it, and more copy it.
3. **Named clip:** "Do the 10-second clip, then name 3 friends." Only the 3 named friends are counted here, but each feels personally asked.

The cause (parks) is the same each time. The **request** changed.

#### Naming what changed

**Sharing friction** is the effort, time, cost or awkwardness needed to pass something on. A 3-minute speech has more friction than a 10-second clip.

A **participation format** is the repeatable recipe that tells people how to join in: what to do, what to make and whom to pass it to. A **built-in nomination** is a step in that recipe where taking part includes naming who goes next.

#### Representational: count the next generation

Call the number of people asked $n$. Call the share of them who take part $p$.

| Version | People asked $n$ | Share who join $p$ | $R = n \times p$ | 200 starters, then next two generations |
| --- | --- | --- | --- | --- |
| Long video | 100 | 0.005 (5 per thousand) | 0.5 | 200 → 100 → 50 |
| Short clip | 100 | 0.012 (12 per thousand) | 1.2 | 200 → 240 → 288 |
| Named clip | 3 | 0.4 (40 percent) | 1.2 | 200 → 240 → 288 |

**Worked steps, with the reason for each:**

1. **Find $n$.** This tells you how many chances one participant creates.
2. **Find $p$.** This tells you how often a chance turns into a new participant.
3. **Multiply.** 100 chances at 0.005 each give 0.5 new people on average.
4. **Compare with 1.** At 0.5 the chain shrinks. At 1.2 it grows.
5. **Run two generations.** Multiply by R each time: $200 \times 1.2 = 240$, then $240 \times 1.2 = 288$.

Notice the last two rows. Asking 100 strangers-to-the-task weakly and asking 3 named friends strongly can give the **same R**.

#### Abstract: the rule

$$
R = n \times p
$$

To predict the effect of a design change, ask what it does to $n$, what it does to $p$, and whether the product crosses 1.

A **platform affordance** is something a platform's design lets you do or makes easy, such as a forward button, a tag-a-friend box or a record-your-own-version tool. The platform (carrier) offers affordances. Campaigns build formats out of them.

```mermaid
flowchart LR
    A["One participant"] -->|"asks n people"| B["People asked"]
    B -->|"share p joins"| C["New participants"]
    C -->|"next generation"| A
    M["Participation format<br/>(the campaign's recipe)"] -.->|"can set n and shift p"| A
    F["Sharing friction<br/>(effort to pass it on)"] -.->|"usually lowers p"| B
    P["Platform affordance<br/>(the app's tools)"] -.->|"raises or lowers"| F
```

> [!question] Checkpoint: complete the faded example  
> Invented numbers. A message forwarder reaches 5 people, and 0.3 of them forward it again. The app then makes bulk forwarding more tedious, so the average falls to 2 people. Assume $p$ stays at 0.3.
>
> 1. R before: $5 \times 0.3 = 1.5$
> 2. R after: ______
> 3. Starting from 100 forwarders, the next two generations after the change: ______
> 4. In one sentence, why did the outcome flip?

> [!check]- Answer & Why  
> 2. $2 \times 0.3 = 0.6$  
> 3. $100 \to 60 \to 36$. Before the change it would have been $100 \to 150 \to 225$.  
> 4. The message did not change, but each forwarder created fewer chances, which pushed R from above 1 to below 1.

### First-Principles Mechanism & Misconceptions

#### Why effort and format matter

A chain continues only if someone **does something** again at each step. Liking a message does not move it.

- [Inference] Each extra tap, minute or moment of embarrassment gives some people a reason to stop, so friction usually lowers $p$.
- [Inference] A named request makes ignoring it more noticeable than scrolling past a general one, so nomination can raise $p$.
- A rule such as "name 3" also tells each participant how many people to ask.

#### Misconception: "Only the content decides whether it spreads"

> [!question] Predict  
> WhatsApp, a messaging app, left message wording alone but restricted how already much-forwarded messages could be passed on. If only content mattered, what should happen to the number of these messages sent?

> [!check]- Answer & Why  
> It should stay about the same, because the content is the same. The evidence below shows it did not.

**Refute.** In April 2020, WhatsApp limited "highly forwarded" messages (forwarded about five times or more) so they could go to only one chat at a time. The company later reported a 70% reduction in the number of highly forwarded messages sent worldwide. [whatsapp claims 70 drop in forwarding of viral messages +2](https://www.techadvisor.com/article/738198/whatsapp-claims-70-drop-in-forwarding-of-viral-messages.html)

**Repair.** Content affects whether someone **wants** to pass a thing on. Friction and format affect whether they **do**, and to how many.

**How far this evidence goes:**

- It is the company's own figure, and the sources I retrieved show no comparison group.
- The pandemic was changing behavior at the same time, which is a possible confounder.
- A 70% drop in one kind of message sent is **not** a 70% drop in R.

#### A second test: one extra step on Twitter

Before the 2020 US election, Twitter made the retweet button open a box inviting users to add a comment. By the company's account, plain retweets fell 23%, quote tweets (retweets with a comment) rose 26%, and the two combined fell 20%. [socialmediatoday](https://www.socialmediatoday.com/news/twitter-shares-insights-into-how-its-election-integrity-measures-impacted-u/588958)

The extra step did not reliably produce thoughtful comments. 45% of the added quote tweets were single-word affirmations. Twitter ended the prompt in December 2020. [Engadget](https://www.engadget.com/twitter-ends-quote-tweet-experiment-retweets-003202686.html)

So friction can change **how much** gets passed on without much changing **how carefully** people think.

#### Boundary conditions

- **Effort is not always fatal.** A demanding act can still spread if the format makes it worth watching or hard to ignore.
- **$n$ and $p$ can trade off.** [Inference] Asking people to tag 20 friends may make each tag feel like junk mail, lowering $p$.
- **R changes over time.** [Inference] As fewer people remain who have not joined, $p$ falls. This is a balancing loop.
- **Friction is blunt.** It can slow helpful messages as well as harmful ones.
- **Spread is not persuasion.** A forwarded message is exposure. It does not show that the receiver believes it, feels differently or will act. Nothing gets "injected" into a viewer just because it arrived.

### Contrasting Cases

**Ice Bucket Challenge (2014).** Participants poured ice water over their heads and nominated at least three others; anyone who did not do it within 24 hours was to donate. Many did both. The ALS Association, a charity fighting a nerve disease, raised $115 million. [nysenate](https://nysenate.gov/print/pdf/node/5383126)[als](https://www.als.org/IBC)

**Kony 2012.** The campaign's film about a Ugandan warlord passed 100 million views in six days. Its later street action, Cover the Night, asked people to put up posters. Tens of thousands had pledged on Facebook, but turnout was light in major cities. [alarabiya](https://www.alarabiya.net/articles/2012%2F04%2F21%2F209157)[philanthropy](https://philanthropy.com/blogs/philanthropytoday/turnout-is-light-as-kony-2012-moves-from-screens-to-streets/46730)

| Case | Friction of the act | Built-in nomination? | What it teaches |
| --- | --- | --- | --- |
| Ice Bucket | High for a social post | Yes, at least 3 | A format can carry a demanding act |
| Kony video share | Very low | Not needed to share | Easy passing can produce huge reach |
| Kony poster night | High | [Inference] No named next person required | Reach does not carry over to harder acts |
| **Non-example:** a TV ad with no request | No passing step offered | No | Large reach can come from broadcast alone, with no chain |

[Inference] Friction is one likely reason for the Kony gap, but not the only possible one. Public criticism and a filmmaker's public breakdown came between the film and the poster night. Well-known participants (hubs) also likely helped the Ice Bucket Challenge, so nomination does not get all the credit.

**Discrimination tip:** rewriting the caption changes **content**. Adding "name 3 friends" changes the **format**. Adding a tag-friends button changes an **affordance**. Making people retype the message raises **friction**.

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> Explain how a built-in nomination and an extra confirmation screen can each change R.

> [!check]- Answer & Why  
> $R = n \times p$. A nomination rule sets how many people are asked ($n$) and may raise the share who accept ($p$). A confirmation screen adds friction, so fewer people are likely to complete the share, which lowers R. Neither effect requires changing the message.

> [!question] 2. Discrimination  
> Classify each: (a) a video app adds a button for filming beside someone else's clip; (b) a campaign says "copy this dance, then tag two people"; (c) joining requires buying a $30 kit.

> [!check]- Answer & Why  
> (a) **Platform affordance:** the app's design now allows or eases an action. It also lowers friction.  
> (b) **Participation format with built-in nomination:** it is the campaign's recipe for joining and passing on.  
> (c) **Friction:** money is a cost of taking part, so it likely lowers $p$.

> [!question] 3. Novel transfer  
> Invented case. A government runs a public-diplomacy push, meaning an effort to win goodwill among people abroad. The ask: "Cook our national dish, film it, tag 2 friends." Here $p = 0.3$. A redesign says: "Post a photo of any meal you share with others, tag 4 friends." Now $p = 0.3$ still, even with more tags.
>
> 1. Compute both values of R.
> 2. Which design can grow?
> 3. The ministry then says, "Millions joined, so foreigners now view our country more warmly." Diagnose this claim.

> [!check]- Answer & Why
>
> 1. Original: $2 \times 0.3 = 0.6$. Redesign: $4 \times 0.3 = 1.2$.
> 2. Only the redesign is above 1. It doubles $n$, and the easier task plausibly keeps $p$ from falling.
> 3. The claim is not supported. Posting is a behavior, and it does not by itself show a changed attitude. People might join for their friends or for the food. The looser task may not even mention the country much. A fair test would compare attitudes with a similar group not exposed, ideally by random assignment.

> [!question] 4. Spiral link: Kony 2012  
> A friend says, "Kony 2012 proves that a powerful enough message moves people to act." Use friction to reply.

> [!check]- Answer & Why  
> The film reached enormous numbers when passing it on took very little effort. The poster night asked for far more, and turnout was light. So the reach does not show that viewers were moved enough to do costly things. Friction is a likely part of the explanation, though the criticism and other events in between mean it cannot be credited alone.

### Retention Anchors

**Primitives**

- **Sharing friction:** what it costs the next person to pass it on.
- **Participation format:** the recipe for joining, sometimes with a built-in nomination.
- **Platform affordance:** what the app lets you do or makes easy.

**Causal edges**

- More friction → usually lower $p$ → lower R.
- Nomination rule → sets $n$, may raise $p$.
- New affordance → changes friction → can move R across 1.
- More spread → more exposure, which does **not** establish belief or action.

**Refuted**

- "Only content decides spread." Changing the passing step can change how much moves while the words stay the same.
- "It reached millions, so it persuaded millions." Reach and persuasion need separate evidence.

**Next:** in ch02.it06 you will diagnose a new campaign's reach on your own.
