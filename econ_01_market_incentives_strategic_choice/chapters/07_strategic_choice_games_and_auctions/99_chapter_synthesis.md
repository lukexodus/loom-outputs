## Chapter 7 Synthesis: Strategic Choice: Games and Auctions

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Strategic interdependence: my payoff depends on your choice"] --> B["Write down players, choices, payoffs"]
    B --> C{"Does a later mover see the earlier move?"}

    C -- "No" --> D["Find each side's best responses"]
    D --> E["Nash equilibrium: no profitable solo switch"]
    E --> F["Dominant strategies: possible prisoner's dilemma"]
    E --> G["Several equilibria: coordination or chicken"]
    E --> H["No pure equilibrium: mixed strategies"]
    G --> I["Expectations, focal points, history select one"]

    C -- "Yes" --> J["Backward induction: solve the last move first"]
    J --> K["Only credible threats count"]
    K --> L["Commitment changes a later best choice"]
    L -. "can settle a standoff" .-> G

    M["Penalties or binding rules"] --> N["Payoffs or available choices change"]
    N --> D

    A --> O["Auctions: rivals' information is hidden"]
    O --> P{"Can my bid change the price I pay?"}
    P -- "No, and my value is private" --> Q["Bid your value"]
    P -- "Yes" --> R["Shade the bid"]
    O --> S{"One true worth, known only by estimates?"}
    S -- "Yes" --> T["Lower your estimate to allow for the winner's curse"]
```

**The thread through the chapter:** ask what the other side will do, check whether anyone would want to switch, and then ask what could change that answer.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode |
| --- | --- | --- | --- |
| **A: Best response** vs **B: Dominant strategy** | You are replying to *one* given rival choice | One choice is strictly best against *every* rival choice | "I have no dominant strategy, so I have no good reply" |
| **A: Strictly dominant** vs **B: Never worse** (weakly dominant) | It always pays more than the alternatives | It pays at least as much, sometimes exactly the same (truthful second-price bid) | Reading "never worse" as "always wins" or "always gains" |
| **A: Prisoner's dilemma** vs **B: Chicken** | Grabbing is best whatever the rival does | You would rather yield if the rival pushes | Calling every bad clash a prisoner's dilemma |
| **A: Coordination** vs **B: Chicken** | Each side wants to **match** | Each side wants to push while the **other** gives way | Assuming a focal point removes the conflict of interest |
| **A: Pure strategy** vs **B: Mixed strategy** | At least one set of certain choices is stable (mixing may also exist) | Every set of certain choices tempts someone to switch | Using your own payoffs to find your own mixing chance |
| **A: Payoff table** vs **B: Game tree** | Choices are made without seeing the other's move | A later player sees the earlier move | Believing a threat without checking the last step |
| **A: Cheap threat or promise** vs **B: Commitment** | Words leave later payoffs unchanged | A visible, hard-to-undo action changes later choices | Treating a loud statement as binding |
| **A: Second-price** vs **B: First-price** | The highest rival bid sets your price | Your own bid sets your price | Bidding your full value in first-price and gaining nothing |
| **A: Private value** vs **B: Common value** | Rivals' information would not change what the item is worth to you | Their estimates would tell you something about its worth | Forgetting that winning suggests your estimate was high |

### Interleaved Practice Set

> [!question] Problem 1: One town, one bakery  
> Two bakers, Ana and Ben, each choose whether to open in a small town. Payoffs are (Ana, Ben).
>
|  | Ben: Open | Ben: Stay out |
| --- | --- | --- |
| **Ana: Open** | (−4, −4) | (6, 0) |
| **Ana: Stay out** | (0, 6) | (0, 0) |
>
> a) Find the pure-strategy Nash equilibria. What kind of game is this?  
> b) Ana can first sign a lease that cannot be cancelled and that Ben will see. The payoffs above already include rent. What happens?  
> c) Would announcing "I will definitely open" work just as well?

> [!check]- Answer & Why  
> a) The equilibria are **(Open, Stay out)** and **(Stay out, Open)**. This is **chicken**: each wants the other to give way, and both opening is worst.
>
> b) Ana is now locked into Open. Ben compares −4 with 0 and stays out. Ana gets 6. The lease works because it is visible, hard to undo, and removes her option to back down.
>
> c) Not on the facts given. An announcement leaves her free to stay out. It might act as a focal point, but Ben could announce the same thing.

> [!question] Problem 2: The half-strength fine  
> Two fishers each choose to Restrain or Grab.
>
|  | B: Restrain | B: Grab |
| --- | --- | --- |
| **A: Restrain** | (10, 10) | (3, 14) |
| **A: Grab** | (14, 3) | (6, 6) |
>
> a) Show that this is a prisoner's dilemma.  
> b) A village rule imposes an expected penalty of **3.5** on anyone who grabs. What game is it now?  
> c) How large must the expected penalty be to make restraint dominant?

> [!check]- Answer & Why  
> a) $T=14 > R=10 > P=6 > S=3$. Grab is dominant for both, yet (6, 6) is worse for each than (10, 10).
>
> b) Subtract 3.5 from a player's payoff only when that player grabs:
>
|  | B: Restrain | B: Grab |
| --- | --- | --- |
| **A: Restrain** | (10, 10) | (3, 10.5) |
| **A: Grab** | (10.5, 3) | (2.5, 2.5) |
>
> If the other restrains, grab (10.5 > 10). If the other grabs, restrain (3 > 2.5). It is now **chicken**, with two pure equilibria in which exactly one fisher grabs. A weak penalty changed the type of game without securing cooperation.
>
> c) It must exceed both $T-R=4$ and $P-S=3$, so it must be **greater than 4**.

> [!question] Problem 3: A strange but stable auction  
> In a one-time second-price sealed-bid auction, Ana values a lamp at $80 and Ben values it at $60. These are private values. For this exercise, each knows the other's value. Ana bids $50 and Ben bids $90.
>
> a) Is this a Nash equilibrium?  
> b) Does the lamp go to the person who values it most?  
> c) Is Ben's $90 bid a good general strategy?

> [!check]- Answer & Why  
> a) **Yes.** Ben wins, pays $50, and gains $10. Any bid above $50 leaves that unchanged, and lowering it cannot earn him more. Ana could win only by bidding above $90, which would mean paying $90 for something worth $80 to her.
>
> b) **No.** A stable outcome need not give the item to the highest-value bidder.
>
> c) **No.** If Ana had bid $80, Ben would win, pay $80, and lose $20. Bidding $60 is never worse than bidding $90. A Nash equilibrium tests a reply to *these particular* bids, while dominance compares choices against *all* rival bids.

> [!question] Problem 4: Fare checks  
> A rider chooses to Pay or Dodge. Paying gives the rider −2. Dodging gives 0 if unchecked and −10 if checked. An inspector gets +9 for checking a dodger, −3 for checking a payer, and 0 for not checking. Both compare average payoffs.
>
> a) Find the checking chance and the share of dodging in the mixed equilibrium.  
> b) The fine rises so that being caught gives −20. The inspector's payoffs stay the same. What changes?  
> c) With the original −10, the company makes a public, binding rule to check 30% of the time. What does the rider do?

> [!check]- Answer & Why  
> a) Let $p$ be the checking chance. The **rider's** indifference gives $-10p=-2$, so $p=20\%$. Let $q$ be the dodging share. The **inspector's** indifference gives $9q-3(1-q)=0$, so $q=25\%$.
>
> b) Checking falls to **10%**, because $-20p=-2$. Dodging stays at **25%**, because the inspector's payoffs did not change.
>
> c) Dodging averages $0.3\times(-10)=-3$, which is worse than −2, so the rider **pays**. The binding rule stops the inspector from reducing checks after riders start paying. This is commitment applied to a game that otherwise needs mixing.

### Novel Transfer Challenge

> [!question] The school canteen contract  
> Several firms submit sealed bids for the right to run a school canteen. The highest bid wins and pays its own bid. Nobody knows true student demand, and each firm has its own estimate.
>
> Your firm's estimate implies the following yearly profits **before the auction fee**, in thousands. After winning, you may sign a visible, binding supply contract. A snack kiosk then decides whether to enter. If it enters, you choose to Fight on price or Share the market.
>
| Your earlier choice | Kiosk stays out: (you, kiosk) | Enters, you Fight | Enters, you Share |
| --- | --- | --- | --- |
| No supply contract | (50, 0) | (10, −5) | (25, 15) |
| Sign supply contract | (45, 0) | (22, −5) | (18, 15) |
>
> a) Should you sign the contract?  
> b) A colleague says, "The canteen is worth 45 to us, so bid 45." What is wrong?  
> c) Why might your decision in (a) need checking again after you learn actual demand, before signing?

> [!check]- Answer & Why  
> a) Work backward.
>
> - **Without the contract:** after entry you Share (25 > 10). The kiosk therefore enters (15 > 0), and you get **25**.
> - **With the contract:** after entry you Fight (22 > 18). The kiosk therefore stays out (0 > −5), and you get **45**.
>
> **Sign**, because 45 > 25. The contract lowers your profit from 50 to 45 if the kiosk would stay out anyway, but its effect on the kiosk makes that cost worthwhile.
>
> b) Two things call for a **lower bid**:
>
> - **First-price shading:** bidding the full worth leaves no gain even if the estimate is right.
> - **Winner's curse:** winning suggests your demand estimate may be higher than your rivals' estimates. The 45 should be adjusted downward for what winning would reveal.
>
> The information given does not determine an exact bid.
>
> c) Lower demand could change several payoffs. Recheck whether Fight still beats Share, whether the kiosk still wants to enter, and whether the contract is still worth its cost. The auction fee is already committed after you win and is the same in every branch, so it does not change these comparisons.
