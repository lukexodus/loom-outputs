## The Alliance Dilemma

**[Inference]** This label covers the whole unit. The history is sourced, but the model is a simplification and the readings of why things happened are interpretations. The states Alder, Birch, Cedar, Dale, Elm, Fir, Gale and Harbor are invented, as are their numbers.

### Advance Organizer

So far this chapter has asked, "Will a rival believe my promise?" Now look **inside** the partnership.

An **alliance** here means states promising to help one another militarily, often through a **treaty** (a written agreement between states). Call the state promising protection the **guarantor**, and the state relying on it the **partner**. Many treaties run both ways, but start with one direction.

The problem this unit solves is why states facing the same rival can still quarrel over how firm their promise to each other should be.

**We need these earlier ideas first, because the new model is built from them:**

- **Best response:** your best move can change when you expect the other side's move to change.
- **Extended deterrence and tripwires:** a state tries to discourage attacks on another state, sometimes by placing forces where an attack would hit them too.
- **Costly signals:** actions that a bluffer would find expensive are stronger evidence than free words.
- **Anarchy:** no higher authority reliably forces states to keep their promises.

> [!question] Entry Prediction  
> Birch, a small state, disputes fishing waters with its neighbor Cedar. Alder, a large state, has little interest in those waters. Alder replaces "we care about Birch's security" with a written, public, unconditional promise to fight for Birch.
>
> What happens to (a) Birch's fear of being left alone, (b) Alder's fear of being pulled into war, and (c) Birch's behavior?

> [!check]- Answer & Why  
> (a) It likely falls, because backing out would now be a visible and costly reversal.
>
> (b) It likely rises, because Alder has made staying out harder.
>
> (c) Birch may press its claim more firmly, because it expects help if Cedar fights. The promise aimed at Cedar also changes Birch's best response.

### Intuition to Formalism (Concreteness Fading)

#### Case 1: Help that did not come (1938)

France had a 1924 alliance agreement and a 1925 military pact with Czechoslovakia. In September 1938, France, Britain, Italy and Germany agreed that Germany would annex the Sudetenland, a part of Czechoslovakia. France's refusal to give military support undermined both agreements. [en.wikipedia.com](https://en.wikipedia.com/wiki/Munich_Pact)[historyhit](https://www.historyhit.com/what-was-the-munich-agreement/)

The paper promise existed. The help did not.

#### Case 2: A promise with limits (1954)

The United States and the Republic of China, the government then based on Taiwan, signed a defense treaty on December 2, 1954. Days later they exchanged official letters agreeing that certain use of force would be a matter of joint agreement. Emergency self-defense was treated as an exception. [Mutual Defense Treaty between the United States and the Republic of China +2](https://www.wikipedia.org/wiki/Sino-American_Mutual_Defense_Treaty)

**[Inference]** The United States was offering protection while limiting the chance that its partner's military moves would pull it into a war it had not chosen.

#### Naming the two fears

**Abandonment risk** is the chance that your ally fails to give the help you are counting on, or gives much less of it. Czechoslovakia faced this.

**Entrapment risk** is the chance that your commitment pulls you into a conflict you would rather avoid, over interests you do not fully share. The 1954 letters can be read as a guard against this.

The **alliance dilemma** is the tug between them: a step that lowers one tends to raise the other. The political scientist Glenn Snyder's 1984 analysis describes a choice between supporting and not supporting allies, with tension between these two fears. [cambridge](https://www.cambridge.org/core/journals/world-politics/article/security-dilemma-inalliance-politics/681B1AF11D96E61995028026205CE783)

> [!question] Checkpoint: which fear?
>
> 1. "If we are attacked, will they really come?"
> 2. "What if they start a fight and expect us to finish it?"

> [!check]- Answer & Why  
> 1 is abandonment risk: the worry is missing help. 2 is entrapment risk: the worry is unwanted involvement. Ask which danger the speaker faces, being **left out in the cold** or being **pulled in**.

#### A bridge picture: two roped climbers

<!-- tapestry-visual:start id=ch02.it04.v1 -->
![A taut rope catches a slipping climber but drags the helper; a slack rope keeps the helper stable but leaves the slipping climber exposed.](Attachments/ch02_it04_v1.webp)
*A tighter tie protects one climber while exposing the other.*
<!-- tapestry-visual:end id=ch02.it04.v1 -->

The rope stands for the commitment, the slipping climber for the partner in trouble, and the other climber for the guarantor. **Where the picture breaks:** a rope binds physically, but a treaty does not. With no higher enforcer, a government still chooses whether to act.

#### Worked example: how a promise changes the partner's choice

Birch chooses whether to **press** its fishing claim or **hold back**. These invented numbers score Birch's outcomes.

| What happens | Birch's payoff |
| --- | --- |
| Birch holds back | 0 |
| Birch presses, Cedar gives way | +10 |
| Cedar fights, Alder helps | −5 |
| Cedar fights, Alder stays out | −40 |

Assume Cedar fights with probability 0.4. Let $q$ be the chance that Alder helps, and assume Birch judges it correctly.

**Step 1.** Write the expected value of pressing, which is the average payoff weighted by probability. We need it because Birch does not yet know what the others will do.

$$
EV = 0.6(10) + 0.4\,[\,q(-5) + (1-q)(-40)\,]
$$

**Step 2.** Simplify to $EV = -10 + 14q$.

**Step 3.** Compare with holding back (0). Pressing is better when $q > 5/7$, about 71%. This is Birch's break-even belief.

**Step 4.** Compare two promises.

|  | Looser promise, $q = 0.5$ | Tighter promise, $q = 0.9$ |
| --- | --- | --- |
| Value of pressing | −3 | +2.6 |
| Birch's best response | Hold back | Press |
| Birch left alone if a fight comes | 50 in 100 | 10 in 100 |
| Alder pulled into war over this claim | 0 in 100 (no press) | 36 in 100 ($0.4 \times 0.9$) |

Birch's abandonment risk fell, and Alder's entrapment risk rose.

**Step 5. Check the simplification.** A firmer promise might also make Cedar less willing to fight. Suppose Cedar's chance of fighting drops from 0.4 to 0.2. Alder's chance of being pulled in is then $0.2 \times 0.9 = 0.18$. Deterrence shrinks the danger but does not remove it, and Birch now finds pressing even more attractive (+6.3).

#### Faded example: your turn

> [!question] Dale and Elm  
> Elm gains +6 if its rival gives way. The rival fights with probability 0.5. A fight gives Elm −4 if Dale helps and −20 if Dale stays out. Holding back gives 0.
>
> Elm's value of pressing is $0.5(6) + 0.5\,[\,q(-4) + (1-q)(-20)\,]$.
>
> 1. Find Elm's best response at $q = 0.6$ and at $q = 0.9$.
> 2. At $q = 0.9$, how often in 100 such cases is Dale pulled in?
> 3. At $q = 0.6$, how often is Elm left alone if a fight comes?

> [!check]- Answer & Why  
> The expression simplifies to $-7 + 8q$.
>
> 1. At 0.6 the value is −2.2, so Elm holds back. At 0.9 it is +0.2, so Elm presses. The belief crossed the break-even point of $7/8$.
> 2. $0.5 \times 0.9 = 0.45$, or 45 in 100. Dale is pulled in only if the rival fights **and** Dale helps.
> 3. $1 - 0.6 = 0.4$, or 40 in 100 fights.

#### The picture of the mechanism

```mermaid
flowchart TD
    T["Guarantor tightens commitment"] --> B["Partner expects help more"]
    T --> S["Staying out costs guarantor more"]
    B --> A["Partner's abandonment risk falls"]
    B --> P["Partner may act more boldly"]
    P --> E["Guarantor's entrapment risk rises"]
    S --> E
    T -.-> R["Rival may be less willing to fight"]
    R -. "offsets some danger" .-> E
```

Loosening tends to reverse these effects.

| Guarantor's move | Partner's abandonment risk | Guarantor's entrapment risk |
| --- | --- | --- |
| Unconditional public promise | Down | Up |
| Forces placed as a tripwire | Down | Up |
| Adds conditions on when it will help | Up, at least in excluded cases | Down |
| Makes the commitment less clear | Up | Down |
| Withdraws exposed forces | Up | Down |

#### The third idea: who carries the load?

**Burden-sharing** is how allies divide the costs and risks of their common defense: money, troops, bases and exposure to attack.

**[Inference]** It connects to the two fears like this. A guarantor may hint, "Contribute more, or our help is less certain." That raises the partner's abandonment risk, which may push the partner to contribute. It may instead push the partner to seek other options, and a rival may read the hint as weaker resolve.

#### The invariant rule

> **[Inference]** When allies' interests differ, making a commitment firmer tends to lower the partner's fear of desertion and raise the guarantor's exposure to unwanted war. Loosening tends to do the reverse. Burden-sharing is one arena where allies bargain over that trade.

"Tends to" matters. Check the conditions below before applying it.

### First-Principles Mechanism & Misconceptions

#### Why the trade-off exists

1. **No outside enforcer.** A promise can fail, so the partner has reason to fear abandonment.
2. **Interests overlap only partly.** Both may want the rival deterred, yet disagree about which disputes are worth a war.
3. **Behavior responds to promises.** The guarantor's commitment can change what the partner dares to do.

Making a promise firmer addresses the first problem by making escape harder. That same loss of an easy exit is what exposes the guarantor to the second and third.

#### When the rule weakens

- **Interests are very close:** there is little unwanted war to be pulled into.
- **The promise is not believed:** firmer words that are only cheap talk change little.
- **Deterrence works strongly:** the chance of any fight may fall enough to offset part or all of the added exposure.
- **Conditions can be checked:** "We help if you are attacked, not if you start it" can protect against unprovoked attack while discouraging risky moves. In the Birch example, if Birch expects only $q = 0.2$ for a fight it provokes, pressing is worth −7.2, so it holds back. This works less well when observers dispute who started it.

#### Misconception 1: "Allies share identical interests"

> [!question] Predict  
> Two states sign a treaty against the same rival. Must they agree on when to use force?

> [!check]- Answer & Why  
> **Refute:** No. In a 1955 message, the US State Department said that bombing certain mainland airfields without prior agreement, under the circumstances then existing, would violate the December 10 understanding. The treaty partners still needed limits on each other.  
> [history.state.gov](https://history.state.gov/historicaldocuments/frus1955-57v02/d250)  
> **Repair:** Allies share **some** interests. List separately what each wants to protect and what each would fight over.

#### Misconception 2: "A stronger commitment costs the guarantor nothing"

> [!question] Predict  
> "If our promise is strong enough to deter, we will never have to pay for it." What is missing?

> [!check]- Answer & Why  
> **Refute:** Deterrence can fail, and the partner can change its behavior. In the worked example, the firmer promise took Alder from no entrapment through this dispute to 36 in 100, or 18 in 100 even with stronger deterrence.
>
> **Repair:** Count the benefit (a rival and partner who see real support) alongside the price (less freedom to stay out, and the cost of keeping forces ready).

#### Misconception 3: "A signed treaty settles the matter"

> [!question] Predict  
> A treaty is international law, meaning rules that states accept as binding. Does that make help automatic?

> [!check]- Answer & Why  
> **Refute:** No. France in 1938 shows that a written commitment can go unmet. No world government stood ready to send the French army.
>
> **Repair:** A treaty can still matter, because breaking it may damage trust and carry political costs. It changes incentives without guaranteeing action.

### Contrasting Cases

#### Case A: NATO and the spending bargain

NATO is an alliance of North American and European states. In 2025 its members committed to invest 5% of GDP annually on defence by 2035 (GDP is the value of what an economy produces in a year). At least 3.5% is for core defence, and up to 1.5% for broader security-related items. [nato](https://www.nato.int/en/what-we-do/introduction-to-nato/defence-expenditures-and-natos-5-commitment)

At the July 2026 summit in Ankara, friction remained: the US president expressed dissatisfaction with allied contributions, among other complaints. [janes](https://www.janes.com/defence-intelligence-insights/defence-and-national-security-analysis/ankara-summit-underscores-nato-unity-as-defence-spending-risks-persist)

The pledge was approved by consensus, so it reflects member governments' agreement, not an organization taxing them from above. **[Inference]** US pressure and European worry about US support are part of the explanation for higher pledges, alongside concern about Russia. This unit does not measure how much each mattered. [Wikipedia](https://en.wikipedia.org/wiki/Agreement_on_5%25_NATO_defence_spending_by_2035)

#### Case B: the small ally that fears being pulled in

Fir hosts its large ally's air base. The large ally enters a quarrel far away, and its opponent warns that any base used in a fight is a target. Fir now fears **entrapment**, even though it is the weaker partner. It may set limits on how the base can be used, at the price of making its ally doubt Fir's support.

#### Non-example: a regional grouping without a promise to fight

ASEAN, the Association of Southeast Asian Nations, is not a military alliance, and a member's armed conflict with an outsider does not require the others to join. ASEAN membership alone therefore does not create the military promise this model is about. Some members have separate defense treaties, which you would analyze individually. [thejakartapost](https://www.thejakartapost.com/opinion/2024/09/30/asean-and-the-south-china-sea-constraints-and-pathways.html)

| Question | NATO case | Fir's base | ASEAN membership alone |
| --- | --- | --- | --- |
| Military promise to analyze? | Yes | Yes | No |
| Main issue shown | Burden-sharing and doubts about support | Entrapment of the smaller ally | Cooperation without a duty to fight |
| Lesson | Allies bargain over the load | Entrapment can run either way | Membership in a group is not automatically an alliance |

### Exit Check (Unassisted Production)

Answer each before opening it.

> [!question] 1. Explain the mechanism  
> Why can one act, firming up a promise, move abandonment risk and entrapment risk in opposite directions?

> [!check]- Answer & Why  
> It makes staying out harder for the guarantor. The partner gains because desertion is less likely. The guarantor loses an exit, and the partner may act more boldly because it expects support. A complete answer includes both the lost exit and the partner's changed behavior.

> [!question] 2. Tell them apart  
> Classify each concern: (a) "We supply most of the troops while they supply little." (b) "Their leader may provoke a war we must join." (c) "Their new government may not show up."

> [!check]- Answer & Why  
> (a) Burden-sharing, because it concerns who carries the load. (b) Entrapment risk, because it concerns unwanted involvement. (c) Abandonment risk, because it concerns missing help.

> [!question] 3. New intelligence case  
> Gale protects Harbor. An analyst's brief says:
>
> - Gale's leader declared that partners "must pay more."
> - Gale withdrew 2,000 of its 10,000 troops from Harbor.
> - "Gale plans to desert Harbor."
>
> Separate observation, inference and assumption. Then predict what may happen to both fears and to burden-sharing.

> [!check]- Answer & Why  
> **Observations**, if the reports are accurate: the statement and the withdrawal of 20% of the troops.
>
> **Inference:** "Gale plans to desert Harbor." It assumes the withdrawal reveals a lasting intention, when it could be a bargaining move or a military reshuffle.
>
> **Prediction:** Harbor's abandonment risk likely rises. Gale's entrapment risk may fall somewhat, since fewer of its forces are exposed. The remaining 8,000 still tie Gale to Harbor's fate. Harbor may offer to pay more, seek other support or build its own forces.
>
> **What to watch:** whether Gale names a price for returning the troops, moves more out, or continues joint defense planning. Update on each observation instead of treating the first sign as proof.

> [!question] 4. Spiral link  
> To calm Harbor's fears, Gale can give another speech or station troops where an attack would hit them. Which is the stronger signal, and what does it do to Harbor's best response and Gale's exposure?

> [!check]- Answer & Why  
> The exposed troops are usually the costlier signal, because an attack would harm Gale directly and make staying out harder. Harbor's abandonment risk falls. If Harbor's choice is sensitive to expected support, holding firm in a dispute may now become its best response. That can raise Gale's entrapment risk. The feature that makes the signal believable also narrows Gale's escape route.

### Retention Anchors

**Primitives**

- **Abandonment risk:** the help I count on may not come.
- **Entrapment risk:** my commitment may pull me into a fight I would rather avoid.
- **Burden-sharing:** how allies split costs and risks.

**Causal edges [Inference]**

- Firmer commitment → partner's abandonment risk tends to fall.
- Firmer commitment → guarantor's exit narrows and partner may grow bolder → entrapment risk tends to rise.
- Stronger deterrence → may offset some of that danger.
- Doubt about support → partner may pay more or look elsewhere.

**Refuted**

- Allies have identical interests.
- A stronger promise is free for the guarantor.
- A treaty enforces itself.

**Your learning arc:** you began with whether a rival believes a promise. You can now ask how that belief also changes the ally's choices and the guarantor's freedom. Next, in Reading Commitment Texts, you will examine how the wording of promises shapes these risks.
