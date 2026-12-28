## Greedy or Insecure? Diagnosing the Adversary

### Advance Organizer

**Goal.** Given one threatening behavior, you will explain it two ways, find the evidence that separates the explanations, and predict how your response could backfire.

**Refresher on what you need**

- **When deterrence fails (ch01.it06):** In Korea in 1950 and the Falklands in 1982, attackers moved when they doubted the defender would fight.
- **Security dilemma and spirals (ch03.it02):** Steps one state takes to feel safer can make another feel less safe, and repeated rounds can drive both toward a war neither first wanted.

**When to use this procedure.** Another state has built, moved, demanded or withdrawn something. You must respond, and you do not know *why* it acted.

**Two terms**

- A **greedy state** wants something beyond its own safety, such as territory or dominance. It would still push even if it felt completely safe.
- An **insecure state** acts mainly from fear. It would hold back if it became convinced it was safe.

These are not moral grades, and "greedy" need not involve money. An insecure state can still start a war.

> [!question] Entry Prediction  
> A neighbor moves missiles toward your border. Your government doubles its own troops there and issues a sharp warning. Does war become more likely or less likely? Commit to an answer and give one reason.

> [!check]- Answer & Why  
> **You cannot tell yet.** If the neighbor wants your land and now sees that taking it would cost too much, war becomes less likely. If it moved the missiles because it feared *you*, your troops confirm the fear and war can become more likely.
>
> The naive step that fails is reading the motive straight off the behavior. The missiles are observed. The motive is inferred.

### Conceptual Why + Worked Example

#### The crisis: September 1938

Germany demanded the Sudetenland, a border region of Czechoslovakia where many German speakers lived. Britain, France, Italy and Germany met at Munich and agreed that Germany could annex it (formally take it over), in return for a promise of peace. [encyclopedia.ushmm.org](https://encyclopedia.ushmm.org/narrative/7295/en)

**Step 1. State only what was observed.** Germany demanded a specific region and threatened force to get it.

*Why:* If "Germany wants to dominate Europe" goes into the description, you have answered the question before testing it. This is the observed, inferred or assumed sorting from ch00.it04.

**Step 2. Write the greedy account.** Germany wants to dominate its region. The German speakers are a convenient argument, and each gain will support the next demand.

**Step 3. Write the insecure or limited-aim account.** Germany was restricted after the First World War and feels exposed. It wants safety and the return of German speakers, and will stop once it has them.

*Why write both:* Each must be strong enough that a sensible official could believe it. A weak rival story makes your favorite look proven.

**Step 4. Find where the two accounts predict different things.**

| Possible next event | Greedy account | Limited-aim account | Separates them? |
| --- | --- | --- | --- |
| Germany keeps rearming | Expected | Expected | No |
| Germany says it wants peace | Expected (to calm others) | Expected | No |
| Germany takes land mostly inhabited by non-Germans | Expected | **Not expected** | **Yes** |

**Motive-diagnostic evidence** is evidence that is much more likely under one account of motive than under the other. A CIA method for weighing rival explanations calls this quality "diagnosticity": some evidence helps far more than other evidence in judging which explanation is more likely. [en.wikipedia.com](https://en.wikipedia.com/wiki/Analysis_of_competing_hypotheses)

#### What happened next

In March 1939, German forces occupied the Czech lands, breaking the Munich agreement. This was the third row of the table. Britain's leader, Neville Chamberlain, ended his policy of appeasement (giving in to demands to keep the peace), judging that Hitler's aim went beyond revising the post-war settlement to dominating the region. Britain then promised to aid Poland if Germany attacked it. [lsa.umich.edu](https://sites.lsa.umich.edu/ww2/?p=30)[germanhistorydocs](https://germanhistorydocs.org/en/nazi-germany-1933-1945/the-occupation-of-prague-a-motorcycle-division-on-the-charles-bridge-march-15-1939.pdf)

Two lessons follow. A signed agreement had no higher enforcer behind it. And the clearest evidence arrived only after the concession had been made.

**Step 5. Predict both responses under both accounts.**

| Your response | If the adversary is greedy | If the adversary is insecure |
| --- | --- | --- |
| **Firmness** (threats, forces) | Can deter, if believed | **Backfires:** confirms its fear and feeds a spiral |
| **Reassurance** | **Backfires:** it takes the gain and may doubt your resolve | Can calm the fear |

**Reassurance** is an action meant to convince the other side that you do not aim to harm it, usually on condition that it also holds back. Words alone are cheap talk. Stronger reassurance is a costly signal that:

1. answers the fear the other side actually has,
2. can be checked, and
3. gives away little that you could not recover or defend against.

#### The two models

The table has two famous columns, developed by the political scientist Robert Jervis.

- The **deterrence model** warns that conciliation offered in hope of better behavior can instead produce worse behavior. It fits a greedy adversary. [web.mit.edu](https://web.mit.edu/17.423/www/Archive98/handouts/spiral.html)
- The **spiral model** warns that punishment meant to improve behavior can instead make it worse. It fits an insecure adversary. [web.mit.edu](https://web.mit.edu/17.423/www/Archive98/handouts/spiral.html)

Neither model is correct in general. Your diagnosis decides which warning matters more.

```mermaid
flowchart TD
    B["Observed behavior"] --> G["Greedy account"]
    B --> I["Insecure account"]
    G --> D["Where do predictions differ?"]
    I --> D
    D --> E["Gather that evidence"]
    E -->|"Favors greedy"| F["Lean firm<br/>Risk if wrong: spiral"]
    E -->|"Favors insecure"| R["Lean reassure<br/>Risk if wrong: exploitation"]
    E -->|"Fits both"| M["Defensive firmness plus<br/>limited reassurance"]
```

#### Why diagnostic evidence works: count it

Imagine 100 states in similar situations: 40 greedy and 60 insecure. These numbers are invented to show the logic.

| Evidence | Greedy states showing it | Insecure states showing it | Share of those showing it that are greedy |
| --- | --- | --- | --- |
| Buys more tanks | 32 of 40 (80%) | 48 of 60 (80%) | 32 of 80 = **40%** |
| Rejects an offer that fully meets its stated fear | 30 of 40 (75%) | 12 of 60 (20%) | 30 of 42 ≈ **71%** |

Buying tanks may be alarming, but here it teaches you nothing about motive: you started at 40% and stayed there. Rejecting the offer moves you a long way, though not to certainty.

#### From probability to decision

Score each outcome for your own state, where higher is better. These scores are also illustrative.

|  | Greedy | Insecure |
| --- | --- | --- |
| Firmness | 7 | 4 |
| Reassurance | 1 | 8 |

Let $p$ be the probability that the adversary is greedy.

$$
EV_{\text{firm}} = 7p + 4(1-p) = 4 + 3p
$$

$$
EV_{\text{reassure}} = 1p + 8(1-p) = 8 - 7p
$$

Set them equal: $4 + 3p = 8 - 7p$, so $p = 0.4$. Above 0.4, firmness scores higher. Below it, reassurance does.

At the starting 40% you are exactly on the line. After the rejected offer, $p \approx 0.71$ and firmness is clearly better. Notice that firmness can be the better choice even when greed is *less* likely than not, because being exploited is so costly here.

#### Misconception 1: "Firmness is right whatever the motive"

From late 1961, India pursued its "Forward Policy," placing posts in border territory that China also claimed. China attacked in October 1962. The scholar John Garver argues that China misread India's intentions in Tibet, and that this and the confrontational Forward Policy helped produce the war. Moves meant to hold a line can look like part of a larger threat to a fearful state. [hg.gatech.edu](https://hg.gatech.edu/node/161851/xml)

This reading is disputed. Others argue China's military preparations began before the Forward Policy, and Garver also points to Mao's domestic political needs. What the case supports is limited: firmness does not reliably produce restraint. [hg.gatech.edu](https://hg.gatech.edu/node/161851/xml)

#### Misconception 2: "Any concession invites further aggression"

In October 1962 the United States stopped weapons shipments to Cuba with a naval "quarantine" (a partial blockade) to force the issue of Soviet missiles there. That was firmness. It also reached an arrangement with the Soviet Union: the Soviets would withdraw their missiles, and the United States would pledge not to invade Cuba and would remove its own Jupiter missiles from Turkey. The Turkey part was private, and those missiles were gone by April 1963. [wilsoncenter](https://wilsoncenter.org/blog-post/jupiter-missiles-and-endgame-cuban-missile-crisis-sealing-deal-italy-and-turkey)[history.state.gov](https://history.state.gov/milestones/1961-1968/cuban-missile-crisis)

The Soviets withdrew, and the concession was not followed by a comparable new demand over Cuba. One case does not show that concessions are safe. It does show that "*any* concession invites aggression" is too strong. Here the concession was limited, tied to a specific action in return, and paired with firmness.

### Faded Example

*This case is fictional.* Kesta places anti-ship missiles on its own coast, facing a narrow sea lane that its neighbor Varo depends on for imports. Varo's navy has recently held large exercises just off that coast.

- **Step 1, observed:** Kesta deployed anti-ship missiles on its coast.
- **Step 2, greedy account:** Kesta wants control of the chokepoint so it can pressure Varo into giving up other claims.
- **Step 3, insecure account:** *You write it.*
- **Step 4, evidence:** Which item best separates the accounts? *Choose and explain.*
  - (a) Kesta raises its defense budget.
  - (b) Kesta's leader declares that Kesta loves peace.
  - (c) Varo offers to move exercises far offshore, with observers to verify it, if Kesta withdraws the missiles. Kesta refuses and adds a claim to a Varo island.
- **Step 5, count:** Of 50 comparable states, 10 are greedy and 40 insecure. Behavior (c) appears in 8 greedy and 8 insecure states. *How much does it move the estimate?*
- **Step 6, backfire:** *How could firmness backfire? How could reassurance?*

> [!question] Complete Steps 3 to 6  
> Write your answers before opening the key.

> [!check]- Answer & Why  
> **Step 3.** Kesta fears that Varo's navy could strike or cut off its coast, and wants to keep that navy at a distance. It would pull back if convinced Varo posed no threat. This account works because it explains the *same* deployment using the recent exercises.
>
> **Step 4: (c).** A fearful state has a reason to accept a checkable offer that removes its fear. Refusing it *and* adding a claim is much more expected from a state with larger aims. Item (a) fits both accounts. Item (b) is cheap talk that either kind of state can produce.
>
> **Step 5.** The starting share of greedy states is 10 of 50, or 20%. Among the 16 that show (c), 8 are greedy, or 50%. The evidence is strong, yet half of these states are still insecure. Strong evidence can move you a long way from a low starting point without settling the matter.
>
> **Step 6.** If Kesta is insecure, a Varo naval buildup confirms the fear, and Kesta may add more missiles. If Kesta is greedy, moving the exercises away for nothing in return gives it room at the chokepoint and may suggest Varo will yield again.

### Boundary Conditions & Failure Modes

**Motives can be mixed.** A state may fear you and also want your territory. A **limited-aim state** wants one specific thing beyond safety and may stop there. In 1982 Argentina sought islands it claimed, so calming its security fears would not have answered that aim.

**Motives can change.** New leaders or easy gains can alter what a state wants. Recheck the diagnosis as evidence arrives.

**Evidence can be staged.** A greedy state may accept small offers to look harmless. Give more weight to actions that would be costly for it to fake.

**Self-image matters.** A state with large aims may still see itself as the victim, and treat your threat as unprovoked. Threats are safest when the other side is an aggressor and knows it. [web.mit.edu](https://web.mit.edu/17.423/www/Archive98/handouts/spiral.html)

**Waiting has a price.** Better evidence may arrive after the chance to deter has weakened. Compare acting now with waiting.

**Paper and institutions do not enforce themselves.**

- A treaty reassures mainly when compliance can be checked and breaking it has consequences that states are willing to impose.
- The UN Security Council can act only as far as its members agree, and any of its five permanent members can veto a binding resolution.
- Heavy trade does not prove limited aims or prevent war: Britain and Germany were major trading partners before fighting in 1914.

### Exit Check (Unassisted Problem & Transfer)

> [!question] 1. Unassisted problem  
> *Fictional case.* Orun and Telm have a treaty that limits troops near their border and lets each inspect the other. Orun suspends inspections, one month after Telm joined a military alliance with a much stronger state.
>
> Write both accounts, name one piece of evidence that separates them, and state how firmness and reassurance could each backfire.

> [!check]- Answer & Why  
> **Observed:** Orun suspended inspections after Telm joined the alliance. The motive is not observed.
>
> **Greedy account:** Orun wants to gather forces unseen so it can seize territory or coerce Telm, and uses the alliance as an excuse.
>
> **Insecure account:** Orun fears that allied forces will be based next door, and suspended inspections to protest or to hide its weakness.
>
> **Separating evidence:** Offer a verifiable limit on allied forces in Telm in exchange for restored inspections. Acceptance and compliance favor insecurity. Rejection, combined with a new territorial demand or a buildup of bridging and assault units, favors greed. "Orun criticizes the alliance" does not separate them well, since both accounts predict it.
>
> **Backfires:** Firmness, such as stationing allied troops at the border, could confirm an insecure Orun's fear. Reassurance, such as a permanent ban on allied forces for a verbal promise, could leave Telm exposed to a greedy Orun. It could also raise Telm's abandonment risk. A better first move is reversible: a time-limited limit that depends on inspections resuming, while defensive cooperation continues.

> [!question] 2. Transfer: judge an intelligence estimate  
> An estimate reads: "Dessa has laid minefields and built fixed bunkers along its mountain border and held a surprise exercise. Dessa plans to attack. We recommend the largest possible show of force."
>
> The probability that Dessa is greedy is judged to be 0.3. Your scores are: firmness 6 if greedy and 2 if insecure; reassurance 0 if greedy and 8 if insecure. What is wrong with the estimate, and which response scores higher?

> [!check]- Answer & Why  
> **The problem:** The estimate jumps from behavior to intention and offers no rival account. Minefields and fixed bunkers mainly help a defender, so they fit an insecure Dessa at least as well, and probably better. A surprise exercise is more ambiguous. Ask what forces took part and whether they stayed near the border.
>
> **The calculation:**
>
> $$
> EV_{\text{firm}} = 6(0.3) + 2(0.7) = 3.2
> $$
>
>
>
> $$
> EV_{\text{reassure}} = 0(0.3) + 8(0.7) = 5.6
> $$
>
> Reassurance scores higher. The threshold is where $2 + 4p = 8 - 8p$, giving $p = 0.5$.
>
> **What to do:** Keep a defensive guard in place, offer a limited and checkable reassurance, and name the evidence that would push $p$ above 0.5, such as assault and bridging units moving forward to stay.

### Retention Anchors

**Decision triggers**

- "They did X, so they intend Y" → write the rival account.
- "This is alarming" → ask whether the other account predicts it too.
- "Stand firm" or "give ground" → say what happens if the motive diagnosis is wrong.

**Invariants**

- One behavior can fit both greed and insecurity.
- Evidence separates accounts only if its likelihood differs between them.
- The best response depends on both the probabilities and the stakes of each mistake.
- Reassurance and firmness can be used together.

**Error traps**

- Treating capability as proof of intention.
- Treating statements of peace as strong evidence.
- Assuming firmness is always the safe choice.
- Assuming every concession is appeasement.
- Treating insecurity as harmlessness.
