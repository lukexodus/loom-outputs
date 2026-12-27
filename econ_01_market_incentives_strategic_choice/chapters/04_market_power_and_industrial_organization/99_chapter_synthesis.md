## Chapter 4 Synthesis: Market Power and Industrial Organization

### Cross-Unit Mental Model Map

The chapter asks three questions in turn: **how does a powerful seller price, can that power last, and what can a rule change?**

```mermaid
flowchart TD
    A["Market power: raise price without losing every buyer"]
    A --> B["One price: selling more cuts price on earlier units"]
    B --> C["Marginal revenue falls below price"]
    C --> D["Choose quantity where MR = MC"]
    D --> E["Read price from demand: markup P - MC"]
    D --> F["Worthwhile trades blocked: deadweight loss"]

    A --> G["Sort buyers and block resale"]
    G --> H["Different prices for different buyers"]
    H --> I["Total value rises or falls, depending on who gets served"]

    E --> J{"Can the next firm enter and cover all costs?"}
    J -->|Yes| K["Entry lowers price and/or sales per firm"]
    K --> L["Profit and market power shrink"]
    J -->|No| M["Barrier: law, scale or input control"]
    M --> A

    N["Cross-side subsidy"] --> O["Network effects grow"]
    O --> P["With switching costs, users hesitate to leave alone"]
    P --> M

    Q["Price cap"] -->|"if placed suitably"| D
    R["Cost-plus"] -->|"weakens"| S["Reason to cut cost"]
    T["Antitrust remedy"] -->|"removes or repairs"| M
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if you swap them |
| --- | --- | --- | --- |
| **A:** Price **B:** Marginal revenue | You ask what one buyer pays | You ask what total revenue gains from one more sale | You forget the money given up on earlier units |
| **A:** MR = MC **B:** Demand curve | Choosing **quantity** | Finding the **price** for that quantity | You report MC or MR as the price charged |
| **A:** Revenue **B:** Profit | Counting money taken in | Subtracting variable and fixed costs | You call a high-sales firm profitable while it loses money |
| **A:** Higher price paid **B:** Deadweight loss | Money moves from buyer to seller | A worthwhile trade never happens | You count the whole markup as lost value |
| **A:** Group pricing by elasticity **B:** Self-selection menu | The seller can identify the group | Buyers must reveal themselves by choosing | A too-attractive basic version pulls premium buyers down |
| **A:** Price discrimination **B:** Cost-based price gap | Costs do not explain the gap | It costs more to serve one buyer | You call every price difference discrimination |
| **A:** Falling average cost **B:** Network effect | More output spreads a fixed cost | Another user changes value for others | You treat a cost advantage as a benefit to users |
| **A:** Network effect **B:** Switching cost | The value comes from who else is there | Leaving costs you time, money or data | You assume removing one removes the other |
| **A:** Cross-side subsidy **B:** Below-cost pricing to remove a rival | It pays through gains on the other side | It pays only if the rival leaves and prices can later rise | You treat every below-cost price as an attack |

### Interleaved Practice Set

Write your numbers and your reason before opening each answer.

> [!question] 1. The water taxi  
> A town's only water taxi faces demand $P = 20 - Q$ seats per day. Each seat costs $4 to serve, and the fixed bill is $40 per day.
>
> a. Find the monopoly quantity, price, profit and deadweight loss.  
> b. A cap of $8 is imposed. What changes?  
> c. Would a cap of $6 be even better?  
> d. Before any cap, a second identical taxi considers entering. It expects the price to fall to $10 and the two boats to split the riders equally. Does it enter?

> [!check]- Answer & Why  
> **a.** $MR = 20 - 2Q = 4$, so $Q = 8$ and $P = 12$. Profit is $(12-4) \times 8 - 40 = 24$. The efficient quantity is 16, so deadweight loss is $\tfrac12 \times 8 \times 8 = 32$.
>
> **b.** Up to 12 seats, each extra sale brings in $8 and needs no price cut on earlier seats. Output rises to 12, profit falls to $4 \times 12 - 40 = 8$, and deadweight loss falls to $\tfrac12 \times 4 \times 4 = 8$.
>
> **c.** Not for long. At 14 seats, profit is $2 \times 14 - 40 = -12$. Each extra seat covers its $4 cost, but the price is below average cost (about $6.86), so the operator eventually exits.
>
> **d.** No. At $10, riders buy 10 seats, or 5 per boat. The entrant earns $6 \times 5 - 40 = -10$. The incumbent's current profit of $24 is not what the entrant will get.

> [!question] 2. The cinema  
> Each seat costs $2. Adult demand is $P = 18 - Q$, and student demand is $P = 10 - Q$.
>
> a. With separate prices, find each price and quantity.  
> b. With one price, the cinema charges $8 and sells 10 adult and 2 student seats. Which system creates more total value?  
> c. Now suppose student demand is only $P = 8 - Q$. Does a one-price rule help students?

> [!check]- Answer & Why  
> **a.** Adults: $18 - 2Q = 2$, so 8 seats at $10. Students: $10 - 2Q = 2$, so 4 seats at $6. Profit is $64 + 16 = 80$.
>
> **b.** One price does. Both systems sell 12 seats, but separate pricing moves 2 seats from adults who value them more to students who value them less. Total value falls from 124 to 120, while profit rises from 72 to 80.
>
> **c.** No. Serving both groups at one price earns at most 60.5 (at $7.50). Serving adults alone at $10 earns 64, so students are priced out. With separate prices they would buy 3 seats at $5, and adults would still pay $10.
>
> **Why it matters:** the same kind of rule can raise or lower total value. Check who gets served.

> [!question] 3. The delivery app  
> An app has 1,000 diners paying $2 a month, each costing $1 to serve. It has 100 restaurants paying $50, each costing $10. Making the app free for diners would give it 2,000 diners and 180 restaurants.
>
> a. Should it go free?  
> b. A regulator then caps the restaurant fee at $30. Assume, to keep it simple, that restaurant numbers stay at 100 or 180 as above. What happens to the diner fee?  
> c. The app also bans restaurants from listing with rivals. Which remedy addresses that directly, and does it guarantee competition?

> [!check]- Answer & Why  
> **a.** Yes. Profit before is $1{,}000 + 4{,}000 = 5{,}000$. Profit when free is $-2{,}000 + 7{,}200 = 5{,}200$. The $3,200 gain from restaurants beats the $3,000 given up on diners.
>
> **b.** The $2 fee returns. With the cap, charging diners earns $1{,}000 + 2{,}000 = 3{,}000$, while going free earns $-2{,}000 + 3{,}600 = 1{,}600$. A rule on one side can move the price on the other.
>
> **c.** An antitrust remedy removing the exclusive clause, if the clause is found unlawful. It does not guarantee competition. A rival still needs both diners and restaurants, and users may hesitate to move first.

> [!question] 4. Name the mechanism  
> Identify each case and the tempting wrong reading.
>
> a. A courier charges more for a fifth-floor delivery because it takes extra labor.  
> b. An editing program offers a free watermarked version and a paid clean version.  
> c. People dislike a chat app but stay because their friends are there.  
> d. A milk tea stall earns a large profit, and anyone can cheaply open beside it.

> [!check]- Answer & Why  
> **a.** A cost-based price gap. It is not price discrimination if the extra cost explains the difference.
>
> **b.** A self-selection menu. Improving the free version is not harmless to revenue, because it can force the premium price down.
>
> **c.** A network effect plus the difficulty of moving together. Staying does not show that the app is the best one.
>
> **d.** Likely entry. Today's profit should not be expected to last if a newcomer can still cover its costs after prices or sales fall.

### Novel Transfer Challenge

> [!question] The charger on the mountain pass  
> A firm may build the only fast charger on a remote pass. It costs $480 per day in fixed costs, plus $10 of power per charge. Tourist demand is $P = 50 - Q$, and local demand is $P = 30 - Q$. Assume no effects on outsiders.
>
> a. Will the firm build if it must charge one price?  
> b. Will it build if it can charge the two groups separately? Is the station worth having?  
> c. Judge three proposals: (i) require one price, (ii) cap every charge at $20, (iii) require a second identical station for competition.  
> d. What must the firm be able to do for two prices to last?

> [!check]- Answer & Why  
> **a. No.** Tourists alone pay $30 for 20 charges, giving $400 before fixed costs. Serving both at the best single price of $25 sells 30 charges and gives $450. Neither covers $480.
>
> **b. Yes.** Tourists pay $30 for 20 charges ($400), and locals pay $20 for 10 ($100). Profit is $500 - 480 = 20$. Buyers gain 250 above what they pay, so total value is **270**. Without the station it is zero.
>
> **c.**
>
> - **(i)** The station is not built, so the rule protects no buyer.
> - **(ii)** At $20 it sells $30 + 10 = 40$ charges and earns $400 before fixed costs. That is an $80 loss, so again no station.
> - **(iii)** Two stations need $960 in fixed costs covered, and competition would push down the $500 that one two-price seller can earn. Duplication makes entry unprofitable. This is a natural monopoly.
>
> **d.** It needs market power, a way to sort buyers (such as vehicle registration) and a way to stop cheap access reaching tourists (such as accounts tied to one car).
>
> **The synthesis:** a monopoly can charge a markup and still be unable to cover its costs with one price. Price discrimination is what makes this worthwhile station possible. A regulator who wants lower prices must also say how the fixed bill will be paid.
