## Chapter 6 Synthesis: Staying in Power: Selectorate Incentives

The chapter turns on one chain: **whom the leader needs** shapes **what the leader pays for**, **how risky defection is** and **which reforms are politically safe**.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Selection rules as practiced"] --> S["Selectorate S:<br/>who has a say"]
    A --> W["Winning coalition W:<br/>whose support is required"]

    W --> P["Private share s = F / W"]
    F["Budget F,<br/>including independent income"] --> P
    P --> G{"Is s smaller than v,<br/>the value of the public good?"}
    G -->|"Yes"| PUB["Public goods keep<br/>support better"]
    G -->|"No"| PRI["Private rewards keep<br/>support better"]

    S --> L["Loyalty norm W / S"]
    W --> L
    L --> C["Supporter compares<br/>staying with switching"]
    PUB --> C
    PRI --> C
    H["Harm borne from policy"] --> C

    R["Proposed reform"] --> LOSE["Who loses if it passes<br/>or if it is refused?"]
    LOSE --> CH{"Do the losers have a removal channel,<br/>and will and can they use it?"}
    C --> CH
    CH -->|"Yes"| RISK["Leader's survival<br/>is threatened"]
    CH -->|"No"| SAFE["Leader can absorb<br/>the grievance"]
    RISK --> DEC["Back, reshape or refuse"]
    SAFE --> DEC
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when you ask... | Use B when you ask... | Failure if you mix them |
| --- | --- | --- | --- |
| **A:** Selectorate (S) / **B:** Winning coalition (W) | Who has a say? | Whose support is required? | Treating every listed voter as indispensable |
| **A:** W / **B:** W/S | How thinly are private rewards divided? | What are a supporter's odds under a challenger? | Assuming a bigger W always means weaker loyalty, even when S also grows |
| **A:** Private goods / **B:** Public goods | Can the benefit be limited to chosen people? | Does everyone receive it, with little loss from sharing? | Calling any government spending a public good |
| **A:** Current reward / **B:** Challenger's promise | What does the supporter get by staying, net of harm? | What is the promise worth after weighting by the chance of inclusion? | Comparing headline offers |
| **A:** Grievance / **B:** Survival threat | Who is hurt? | Can they remove the leader, and will they? | "People are angry, so the government will fall" |
| **A:** Leader survival / **B:** Regime survival | Does this person keep office? | Does the arrangement of rule last? | Reading a change of leader as a change of system |
| **A:** Incompetence / **B:** Survival incentives | Did the leader lack information or ability? | Did the harmful policy help keep essential support? | Inferring motive from a bad outcome alone |

**Limits of the model:** treat its predictions as tendencies. The statistical evidence has been disputed: the theory's authors accepted part of a methodological critique by Clarke and Stone but reported that new tests still strongly supported the theory. Gallagher and Hanson argue that it does not adequately explain durable authoritarian rulers who combine repression with growth-promoting public goods. [cambridge](https://www.cambridge.org/core/journals/american-political-science-review/article/retesting-selectorate-theory-separating-the-effects-of-w-from-other-elements-of-democracy/8118520035F5FBE7E9FD19DD9E2E75B2)[websites.umich.edu](https://websites.umich.edu/~jkhanson/resources/gallagher_hanson11.pdf)

### Interleaved Practice Set

> [!question] 1. The unpopular curfew  
> A ruler has a budget of 600, needs 20 supporters out of 1,000 possible ones, and pays each an equal envelope. A curfew costs each supporter 8. A challenger promises to end it and pay the same envelope.
>
> a) Does a supporter switch?  
> b) What chance of inclusion under the challenger would make the supporter indifferent?  
> c) Redo (a) if the required coalition were 300 and both sides still paid envelopes. Would envelopes remain the sensible tool if a road costing 600 were worth 5 to each supporter?

> [!check]- Answer & Why  
> **a)** The envelope is 600 / 20 = 30, so staying is worth 30 − 8 = **22**. Switching is worth (20 / 1,000) × 30 = **0.6**. The supporter stays despite disliking the curfew.
>
> **b)** Solve p × 30 = 22, so p ≈ **0.73**. The actual chance is only 0.02.
>
> **c)** The envelope is 600 / 300 = 2. Staying is worth 2 − 8 = **−6**, and switching is worth 0.3 × 2 = **0.6**, so the supporter switches. Envelopes are no longer sensible because 2 is less than the road's value of 5. A full forecast would then compare the two sides' offers with roads.
>
> This assumes the odds equal W/S and that the challenger's victory really ends the harm.

> [!question] 2. The coalition triples  
> A leader has a budget of 900 and 600 possible supporters. The required coalition rises from 40 to 120. A road using the whole budget is worth 6 to each person. An adviser says, "The coalition tripled, so roads now beat envelopes, and the challenger's envelope promise is worth more." Check both claims.

> [!check]- Answer & Why  
> **Roads:** wrong. The envelope falls from 22.5 to 7.5, which is still above 6. The switch point is F / v = 900 / 6 = **150** supporters.
>
> **Challenger's promise:** also wrong if the challenger can offer only the same budget share. Its expected value is (40 / 600) × 22.5 = **1.5** before and (120 / 600) × 7.5 = **1.5** after.
>
> **What did change:** the advantage of staying fell from 22.5 − 1.5 = **21** to 7.5 − 1.5 = **6**. The leader's hold is weaker even though the goods choice has not switched. Higher odds were offset by a smaller prize.

> [!question] 3. Millions of voters, nine governors  
> A country has 4 million registered voters. In practice, nine governors control the count, and a president needs five of them. Any of 200 party officials could be appointed governor. The president neglects clinics and gives governors lucrative contracts. A proposal would create an independent vote count. Who matters now, what might change, and who would resist?

> [!check]- Answer & Why  
> **Now:** the effective W is about 5. The relevant pool is closer to the 200 eligible officials than to the 4 million voters, so W/S is about 5 / 200 = 0.025. Contracts are concentrated, and a governor who defects has poor odds of keeping such a position.
>
> **If the count becomes truly independent:** required support could become roughly half of those who vote. Private shares would shrink sharply, making broad goods such as clinics more attractive.
>
> **Resistance:** governors would lose both contracts and importance. The president may refuse if they can remove him during the transition and voters cannot yet protect him. Passing a law would also fall short of delivering an honest count.

> [!question] 4. Licences and royalties  
> A ruler depends on 12 port bosses who profit from import licences. The licences raise prices and slow growth. Mineral royalties fund the state. Which is most likely to make abolition politically safer: (A) a better report on the economic cost, (B) a fall in royalties, or (C) credible replacement income for the bosses, paid before they lose the licences?

> [!check]- Answer & Why  
> **C**, if the payment is large enough and believed. It reduces the essential supporters' loss.
>
> **A** helps if the ruler lacks information, but it does not by itself change who loses.
>
> **B** is ambiguous. It may make citizens' output more important to government income, but it also leaves less money to keep the bosses loyal. It could encourage repair, threaten the ruler or make the ruler guard the licences more tightly.
>
> Also check whether the bosses can remove the ruler and whether any group gaining from abolition can defend it.

### Novel Transfer Challenge

> [!question] The paddle sports federation  
> A fictional world federation has 200 national associations, each with one vote. Its president needs 101. She has 101 million to spend and gives each supporting association a grant of 1 million. An anti-doping programme using the whole budget would be worth 200,000 to each association.
>
> Reformers propose giving the vote to 50,000 athletes, with 25,001 needed to win. Each athlete values the programme at the equivalent of 10,000. The current associations must approve the change.
>
> 1. Why grants now, despite a coalition of more than 100?
> 2. What happens to W, W/S and the preferred spending under the reform?
> 3. Will the president back it?

> [!check]- Answer & Why  
> **1.** Each grant (1 million) exceeds the programme's value to an association (200,000). The switch would require a coalition of 101 million / 200,000 = **505**. "Large" only has meaning relative to F / v.
>
> **2.** W rises from 101 to 25,001, while W/S stays about **0.5**. An equal private share falls to about 4,040, below the athlete's value of 10,000, so the programme now keeps support better. The goods mix can change sharply with little change in inclusion odds.
>
> **3. Probably not, on these facts.** The associations that approve the reform lose their votes' power and their grants. Her current supporters can remove her under the existing rules, while the athletes cannot yet do so. Refusal also disappoints athletes, but they lack a formal removal channel.
>
> **What could change the answer:** athletes organising a credible boycott, sponsors making funding conditional on reform, or a transition that compensates associations. Each must overcome its own problem: boycotts invite free-riding, sponsors must be willing to withdraw, and compensation must be credible.
>
> **Carry forward:** do not stop at "which rules would produce better policy?" Also ask who can adopt those rules and survive doing it.
