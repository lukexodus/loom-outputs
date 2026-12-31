## The Payment-Terms Standoff

### Advance Organizer

Marisol owns a small firm that makes cardboard boxes. Daniel buys boxes for a snack company. They agree on the box, the price and the delivery dates, and then the deal stops.

> Daniel: "Our terms are 90 days."  
> Marisol: "We can't do more than 30."

**Payment terms** say how long the buyer has to pay after receiving the **invoice** (the bill). After three calls, each has repeated their number more firmly.

So far you have studied **distributive (fixed-total) bargaining**, where a gain for one side on a number is a loss for the other. This unit asks what the number is *for*. Sometimes that opens a way out. It never guarantees one.

Two refreshers:

- **Taking a Pitch Apart:** a claim rests on supporting reasons, and often on an unstated assumption.
- **Reservation Points and the Zone of Agreement:** each side has a worst deal it will still accept, and the range both can accept is the ZOPA.

### Entry Prediction

> [!question] Commit before reading on  
> The snack company will order $100,000 of boxes every month. Marisol must pay for cardboard and wages long before day 90, and she can afford to have at most $100,000 of invoices unpaid at any one time. Daniel's finance director wants cash kept in the company while a new production line is built, and any contract under 90 days needs the director's sign-off.
>
> Someone suggests meeting in the middle at **60 days**. Does that solve the problem? Write yes or no, and one reason for each person.

> [!check]- Answer & Why  
> **No.** At 60 days, two months of invoices are unpaid at once, which is $200,000. That is double what Marisol can carry. Daniel also fails: 60 is under 90, so he still needs the sign-off, and his company keeps less cash than the director wants.
>
> Splitting the difference feels fair because it treats the two numbers as the whole problem. The numbers are only each side's proposed way of solving a problem.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: the concrete case, fully worked

**1. Write down each demand.** Marisol demands 30 days and Daniel demands 90. One contract cannot say both.

A **position** is the specific thing a side says it wants.

**2. Ask what each demand does for the person making it.**

|  | Position (the demand) | What goes wrong without it | Interest (the need) |
| --- | --- | --- | --- |
| Marisol | Pay in 30 days | She cannot pay the cardboard mill or her staff | Have cash by about day 30 |
| Daniel | Pay in 90 days | Money leaves during the construction of the new line; he needs special sign-off | Keep company cash until day 90; get a contract he can approve |

An **interest** is the need, concern or goal that a demand is meant to serve. (This has nothing to do with bank interest.)

**3. Notice what the single number was hiding.** "30 or 90 days" sounds like one question. It contains two:

- When does Marisol **receive** money?
- When does the snack company's money **leave**?

These seem to be the same date only because the buyer is assumed to be the one handing Marisol the cash.

**4. Look for an option that separates them.** A finance company pays Marisol on day 30. The snack company pays the finance company the full invoice on day 90. The finance company charges a fee for providing money 60 days early, say 1.5%, or $1,500 per $100,000 invoice. (This is often called *supplier finance*. The fee here is illustrative, and the option exists only if a finance company agrees to it.)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 660 190" role="img" aria-label="Timeline: Marisol receives cash on day 30, the buyer pays on day 90, and a finance company covers the 60 days between." width="100%" fill="currentColor" font-family="sans-serif" font-size="13">  
<title>One number, two dates (svg_diagram)</title>  
<text x="30" y="22" font-weight="bold">One number, two dates (svg_diagram)</text>  
<line x1="60" y1="100" x2="600" y2="100" stroke="currentColor" stroke-width="2" />  
<line x1="60" y1="90" x2="60" y2="110" stroke="currentColor" stroke-width="2" />  
<line x1="240" y1="90" x2="240" y2="110" stroke="currentColor" stroke-width="2" />  
<line x1="600" y1="90" x2="600" y2="110" stroke="currentColor" stroke-width="2" />  
<text x="240" y="75" text-anchor="middle">Marisol receives cash</text>  
<text x="630" y="75" text-anchor="end">Buyer's cash leaves</text>  
<text x="30" y="130">Day 0: invoice</text>  
<text x="240" y="130" text-anchor="middle">Day 30</text>  
<text x="600" y="130" text-anchor="middle">Day 90</text>  
<rect x="240" y="145" width="360" height="30" fill="currentColor" fill-opacity="0.12" stroke="currentColor" />  
<text x="420" y="165" text-anchor="middle">Finance company covers 60 days, for a fee</text>  
</svg>

**5. Check the option against both interests.** Marisol has cash on day 30. Daniel's money stays until day 90, and the contract says 90. Neither gave up the underlying need, although Marisol's demand for a 30-day *contract* was not met.

#### Step 2: the structure

```mermaid
flowchart TD
    P1["Position: pay in 30 days"] -. "cannot both be written" .- P2["Position: pay in 90 days"]
    P1 -->|"What does it do for you?"| I1["Marisol's interest: cash by day 30"]
    P2 -->|"What does it do for you?"| I2["Daniel's interests: keep cash, approvable contract"]
    I1 --> O["Option: finance company pays on day 30, buyer pays on day 90"]
    I2 --> O
    O --> F["Still contested: who pays the 1,500 dollar fee"]
```

#### Step 3: the rule

> **A position is one route to an interest.** When two routes collide, look for other routes. An option is worth agreeing to when it serves each side's interests well enough that each still gains over its BATNA.

A **BATNA** is what you will do if there is no agreement. Meeting a need is not enough if walking away would meet it better.

### First-Principles Mechanism & Misconceptions

**Why can this work?** A position bundles a need together with one particular way of meeting it. Two *ways* can clash while the *needs* do not. Separating them lets you keep the need and change the way. The distinction was popularised by Roger Fisher and William Ury in *Getting to Yes* (1981).

**When does it fail?** When the needs themselves clash. Suppose Daniel's real aim is to get 60 days of free money from suppliers, and Marisol's is never to pay for lending it. Every dollar of that benefit comes out of her. No clever arrangement removes the clash.

#### Misconception 1: "Once we find the interests, they turn out to be compatible"

> [!question] Predict  
> The finance option serves both interests. Is the conflict over?

> [!check]- Answer & Why  
> **No.** Someone has to pay $1,500 on every invoice.
>
> Suppose Marisol earns $8,000 on each monthly invoice before the fee, and her BATNA is smaller orders earning $5,000 a month. Even if she pays the whole fee, she keeps $6,500, so she still gains. Daniel's BATNA is another supplier who accepts 90 days but costs $1,000 more a month. He would pay up to $1,000 of the fee rather than switch.
>
> So Daniel's share can be anywhere from **$0 to $1,000**. That is a ZOPA, and inside it the bargaining is distributive: each dollar added to his share is a dollar off hers. Anchors, concession patterns and leverage all still apply.
>
> **Repair:** finding interests can create room for a deal. It does not decide who gets the gain from it.

#### Misconception 2: "Just ask why, and they will tell you"

> [!question] Predict  
> Daniel asks Marisol, "Why do you need 30 days?" Why might she avoid the full answer?

> [!check]- Answer & Why  
> "We cannot make payroll otherwise" tells Daniel she is under time pressure. He may guess that her other choices are weak and push the whole fee, or a lower price, onto her.
>
> Other answers can mislead for different reasons. Someone may offer a respectable reason ("it's industry standard") in place of the real one, or may not know the reason because a rule came from someone higher up.
>
> **Repair:** treat the answer as a **claim**, then test it:
>
> - Compare what is **said** with what has been **done**. Has the company signed shorter terms with anyone?
> - Label your **guess** as a guess.
> - Try a conditional question: "If your money still left on day 90, would an earlier payment to us be a problem?" The reaction shows whether your guess about the need is missing something.

### Contrasting Cases

The cases below are invented for comparison.

|  | A. Reorganization | B. Crisis response | C. Non-example |
| --- | --- | --- | --- |
| **Standoff** | After a reorganization, two team leads each demand that the only designer report to them | After a billing error, customers demand a manager be fired; the company refuses | A buyer offers $9,000 for a used van; the seller demands $10,000 |
| **Interests** | Lead 1: screens ready for each Friday release. Lead 2: one consistent look across products | Customers: money back and no repeat. Company: keep the person who can repair the system | Buyer: pay less. Seller: receive more |
| **Possible option** | Designer reports to Lead 1, with release days booked ahead; Lead 2 signs off the visual style | Automatic refunds, a published fix, and an outside check of it | None found by asking why; both needs sit on the same dollars |
| **Still contested** | What happens when style sign-off would delay a release | Compensation amount and wording of the apology | The price, settled by alternatives and bargaining |

In A, the reporting line was one route to getting work done, or to controlling its style. In B, a short statement saying "we take this seriously" would have met neither customer need. In C, giving a reason ("I need the money for rent") explains a demand without opening another route.

#### Your turn: a partly completed case

> [!question] Fill in the blanks  
> A shelf bracket sold by a furniture store has snapped. A consumer group demands **"Recall every shelf you have sold."** The store says **"No recall."**
>
> - Store's interest: avoid paying to replace sound shelves.
> - Group's interest: ______
> - An option serving both: ______
> - What is still contested: ______

> [!check]- Answer & Why
>
> - **Group's interest:** no one else gets hurt, and every owner can find out whether their shelf is at risk. "Recall everything" is one route to that.
> - **Option:** recall the faulty production batches, publish how to identify them, contact known buyers and offer free inspection.
> - **Still contested:** which batches count, how soon, and who checks the store's evidence.
>
> The option depends on a fact: the fault really is limited to certain batches. If that is only the store's claim, the group has good reason to ask for independent testing.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism  
> In your own words, why can looking at interests break a standoff, and why might it not?

> [!check]- Answer & Why  
> A demand is only one way of meeting a need. If the ways clash but the needs can be met differently, a new option may exist. If meeting one need necessarily takes from the other, the clash remains. Even with a workable option, the sides may still fight over who pays for it.

> [!question] 2. Discrimination  
> Label each as a position or an interest.  
> (a) "I want the corner office."  
> (b) "I need to take client calls without being overheard."  
> (c) "The launch cannot be later than 1 March."  
> (d) "We need something to show at the trade fair on 10 March."

> [!check]- Answer & Why  
> (a) Position: one specific demand. (b) Interest: a private room elsewhere might serve it. (c) Position: a fixed demand, even though it sounds urgent. (d) Interest: a working demonstration might serve it without a full launch.
>
> The test is to ask, "Could this be for something that another route would also provide?" The labels depend on context, so if the date in (c) were set by law, asking why would not move it.

> [!question] 3. New case  
> A warehouse supervisor says, "Everyone stays until 10:30." A worker says, "I leave at 10:00." The supervisor has a truck arriving at 10:00 that must be unloaded. The worker's last bus leaves at 10:10. Give each interest, one option, and one thing still to bargain over.

> [!check]- Answer & Why  
> **Interests:** the truck gets unloaded that night; the worker gets home.  
> **Options:** the company provides a ride home, or a worker who starts later covers the unloading.  
> **Still to bargain:** who pays for the ride, or what the covering worker receives.
>
> A strong answer also checks the facts and each BATNA. Could the truck arrive earlier? Does the worker have another way home? What happens to each side if nothing is agreed?

> [!question] 4. Spiral link  
> Daniel says, "Head office will never accept anything under 90 days." You learn that his company signed 45 days with another supplier last month. What is said, done and guessed? Then recall *The Lease That Would Not Close*: what should Marisol work out in case no option serves both sides?

> [!check]- Answer & Why  
> **Said:** head office will never accept under 90. **Done:** the company signed 45 days with someone. **Guessed:** that the same exception is open to Marisol. That supplier may be harder to replace, or the contract may fall under a different rule.
>
> The evidence weakens "never" without showing what Marisol can get. If no option works, she should compare the best deal on offer with her BATNA, try to improve that BATNA, and walk away if the deal is worse.

### Retention Anchors

**Primitives**

- **Position:** what a side says it wants.
- **Interest:** the need that the demand serves.

**Causal edges**

- Demands clash → ask what each does → look for other routes.
- Candour can expose weakness → answers may be partial → test them against actions.
- Workable option → check both BATNAs → bargain over the cost and the gain.

**Refuted**

- "Interests always turn out to be compatible." Some collide.
- "A workable option ends the conflict." The split still has to be settled.
- "Asking why gets the truth." It gets a claim to check.
