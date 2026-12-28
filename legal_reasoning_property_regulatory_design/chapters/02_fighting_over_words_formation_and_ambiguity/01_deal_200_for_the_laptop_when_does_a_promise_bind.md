## 'Deal, 200 for the Laptop': When Does a Promise Bind?

### Advance Organizer

You already know how to read a rule's **trigger** (the facts that switch it on), including all-of conditions, any-of conditions and exceptions. You also know that someone must **write, decide and enforce** a rule. In the used-bike sale you saw that a trade can leave both sides better off.

This unit asks **when the law starts holding people to a trade**. Before that moment, either side can usually walk away. After it, walking away can cost money or lead to a court order.

The rules below follow **common-law** systems (such as England, the US and Canada), where court decisions build much of the law. Details differ by place, and some major differences are flagged.

> [!question] Entry Prediction  
> Ria and Ben are chatting. Nothing is signed and no money has moved.
>
| Time | Who | Message |
| --- | --- | --- |
| 10:02 | Ria | "Selling you my laptop: $200. Yours if you want it." |
| 10:05 | Ben | "Would you take $170?" |
| 10:09 | Ria | "No, $200." |
| 10:15 | Ben | "Deal, $200 for the laptop." |
| 10:16 | Ria | 👍 |
| 14:00 | Ria | "Sorry, someone offered $250. Not selling to you." |
>
> Is Ria bound? If so, from **what time**?

> [!check]- Answer & Why  
> **Yes, generally from 10:15**, when Ben's "Deal" reached her. Ria had proposed clear terms, Ben agreed to exactly those terms, and each promised something to the other. No general rule requires signed paper or payment first for a sale like this. Her 👍 only confirms a deal that already existed.

---

### Intuition to Formalism

#### Worked example: one line at a time

| Message | What it does | Why |
| --- | --- | --- |
| 10:02 | **Offer** | It names the item and price, and shows that a "yes" will settle it. |
| 10:05 | A question | Ben is testing for a lower price without turning $200 down. The offer stays open. |
| 10:09 | Offer repeated | Same terms, still open. |
| 10:15 | **Acceptance** | Ben says yes to those exact terms, and Ria receives it. |
| 10:16 | Nothing new | The deal already formed. |
| 14:00 | Broken promise | A better price does not undo an earlier deal. |

Two new terms:

- An **offer** is a proposal definite enough that a plain "yes" closes the deal.
- An **acceptance** is that "yes": agreement to the offer's terms, communicated to the person who made it.

The test is what a **reasonable reader** of the messages would understand, not what someone privately meant.

#### The second ingredient: something in return

Now change the story. Ria writes, "I'll give you my laptop next week." Ben replies, "Yes please!" There is a proposal and a yes, but Ben gives nothing back.

**Consideration** is the legal name for the exchange: each side gives or promises something *in return for* what the other gives or promises. A bare promise of a gift generally does not bind.

#### The third ingredient, for some deals only: writing

A **writing requirement** says that certain deals cannot be enforced without written evidence, usually **signed**. Sales of land are the classic example.

#### The life of an offer

```mermaid
flowchart TD
    A["Chat, adverts, questions:<br/>nobody bound"] -->|"offer made"| B["Offer open"]
    B -->|"mere question"| B
    B -->|"rejected, withdrawn<br/>or expired"| D["Offer dead"]
    B -->|"counteroffer"| E["Old offer dies,<br/>new offer, roles swap"]
    E --> B
    B -->|"matching yes<br/>is communicated"| C{"Something given<br/>both ways?"}
    C -->|"no"| F["Bare promise:<br/>generally not binding"]
    C -->|"yes"| G{"Writing rule<br/>applies?"}
    G -->|"no"| H["Binding deal"]
    G -->|"yes, and satisfied"| H
    G -->|"yes, not satisfied"| I["Generally<br/>unenforceable"]
```

**The invariant:** a binding deal normally needs **offer AND matching acceptance AND exchange**, plus **writing IF** a writing rule covers that kind of deal.

---

### First-Principles Mechanism & Misconceptions

#### Why draw a line at acceptance?

Before agreement, each person needs freedom to compare options. Ria may find a better buyer, and Ben may find a better laptop. After agreement, each needs to **rely** on the other: Ben stops shopping and Ria stops advertising. Offer and acceptance mark the switch from the first state to the second.

This gives some working rules:

- **Withdrawal:** an offer can generally be withdrawn any time before acceptance, if the other person learns of the withdrawal in time.
- **Counteroffer:** replying "I'll give you $170" rejects the $200 offer and proposes a new one. Ben cannot later insist on the old one.
- **Silence:** "If I don't hear from you, you've bought it" generally does not bind the silent person.
- **Adverts:** a general "Laptop for sale, $200" is usually an invitation to make offers. Otherwise one seller with one laptop might owe it to fifty people who said yes.

#### Who carried the risk before 10:15?

| Risk | Before acceptance | After acceptance |
| --- | --- | --- |
| Ria sells to someone else | **Ben** bears it | Ria can be made to pay for Ben's loss |
| Ben buys elsewhere | **Ria** bears it | Ben can be made to pay for Ria's loss |

Suppose Ben had spent $12 on a taxi to get cash *before* saying yes. In 100 similar cases, the seller sells elsewhere first in 15. His expected loss is $15 \times \$12 / 100 = \$1.80$, and he carries it. The cheap protection is to **accept first, then spend**.

#### On paper versus in practice

Say a similar laptop costs Ben $240 elsewhere. His claim against Ria is roughly the extra $40. Courts usually award money for ordinary goods and do not order them handed over.

Now suppose suing costs a $30 fee plus half a day of work worth $50. He would spend $80 to recover about $40, even counting on a win (a fee may be refunded, but lost time often is not). Ria is bound **on the books**, yet may face little pressure **in action**. Reputation or a marketplace rating may matter more than a court.

#### Why require exchange?

In the bike sale, trade created **surplus**. If Ria would accept $150 and Ben would pay up to $240, a $200 price gives Ria $50 and Ben $40, for a joint gain of $90. Courts have a stronger reason to spend effort enforcing two-way trades than one-sided generosity, which people may reasonably rethink.

The limits of this rule matter:

- Courts generally **do not check that the exchange is equal or wise**. A cheap price is still a price.
- Consideration need not be money. In the US case *Hamer v. Sidway*, an uncle promised his nephew $5,000 for giving up drinking, tobacco and certain gambling until age 21. Giving up those freedoms counted.
- A gift **already handed over** is different from a promise to give. The giver generally cannot take it back.
- Some gift promises can bind through a special formal document, or where someone reasonably relied on them. **Civil-law** systems (built mainly on written codes) generally do not require consideration, though they often demand formalities for gifts.

#### Why require writing?

Land deals are large, long-lasting and can affect later buyers. A signed record makes it harder to invent a deal or misremember one.

This is a **bright-line rule**, with a price. It can defeat an honest spoken deal (**over-inclusion**). It can also offer a **loophole**: someone who truly agreed points to the missing signature and walks away. So a stricter form rule does not automatically make people keep promises. It can shrink the set of promises a court will enforce.

Land ownership is also **not one indivisible right**. An owner can keep the land while giving a neighbor an **easement**, meaning a right to use it for a particular purpose, such as crossing a driveway. Granting one by agreement generally needs writing too. (Easements can sometimes arise in other ways, not covered here.)

Writing rules are not only about land. In the US, for example, sales of goods for $500 or more generally need a signed writing, subject to exceptions.

#### Two misconceptions

> [!question] Predict: Misconception 1  
> "No signed formal document means no contract." Test this on a spoken agreement to mow a lawn for $20, followed by "OK."

> [!check]- Answer & Why  
> **Refute:** it is generally a contract. There is an offer, an acceptance and an exchange, and no writing rule covers it.
>
> **Repair:** agreement plus exchange creates most everyday contracts. Writing is an *extra* condition for listed kinds of deal. It is still useful elsewhere as **proof**, because "what binds" and "what you can show a court" are different questions.

> [!question] Predict: Misconception 2  
> Your aunt says, "I promise you my bike on your birthday." You say, "Thank you, I accept!" Can you enforce it?

> [!check]- Answer & Why  
> **Refute:** generally no. Saying "I accept" does not create an exchange.
>
> **Repair:** ask, "What did the promise-receiver give, or promise, **to get this**?" If the answer is nothing, it is a bare gift promise. "My bike if you paint my fence" would be different.

#### Where the model stops

Friends agreeing to meet for lunch usually do not intend a legal deal. Special rules also protect children and refuse to enforce illegal deals. For instant messages, acceptance generally counts when it reaches the other person, but posted acceptances have a different older rule.

---

### Faded Example

> [!question] Complete the last three rows
>
| # | Message | Status |
| --- | --- | --- |
| 1 | Sam, to a group chat: "Bike for sale, $120." | Invitation to make offers |
| 2 | Jo: "I'll give you $100." | Offer by Jo |
| 3 | Sam: "$110 and it's yours." | Counteroffer; Jo's $100 is dead |
| 4 | Jo: "Could I pay Friday?" | ? |
| 5 | Sam: "Sure, $110, pay Friday." | ? |
| 6 | Jo: "OK, done." | ? |

> [!check]- Answer & Why
>
> - **Row 4:** a question. It neither accepts nor rejects, so Sam's offer survives.
> - **Row 5:** Sam's offer, now including Friday payment. Jo is not yet bound.
> - **Row 6:** acceptance. The deal forms here: bike for $110. Paying on Friday is *performing* the deal, not forming it.

---

### Contrasting Cases

| Case | Offer and yes? | Exchange? | Writing problem? | Result |
| --- | --- | --- | --- | --- |
| Laptop chat | Yes | Yes | No | Binding |
| Aunt's promised bike | A proposal and a yes | **No** | Not the issue | Generally not binding |
| Spoken sale of a strip of land | Yes | Yes | **Yes** | Generally unenforceable |
| Flax deal sealed with 👍 | Yes | Yes | Satisfied | Binding |

The last row is a real Canadian case, *South West Terminal v. Achter Land & Cattle*. A grain buyer texted a contract for flax, the farmer replied 👍, and he did not deliver. The farmer's side argued that the emoji only confirmed receipt. The courts found a signed, binding contract, and the farmer's company was left owing more than $82,000, plus interest and costs. The appeal court split two to one on whether the emoji was a valid signature on those facts, and Canada's Supreme Court declined to hear a further appeal. [supreme court wont hear thumbs up emoji case involving saskatchewan farmer +3](https://www.ctvnews.ca/canada/article/supreme-court-wont-hear-thumbs-up-emoji-case-involving-saskatchewan-farmer/)

The lesson is **not** "👍 always means yes." In Ria's chat it came after the deal. In the flax case it was the disputed yes itself.

---

### Exit Check

Answer each before opening it.

> [!question] 1. Mechanism recall  
> On Monday Ria says, "$200, and I'll hold the offer open until Friday." On Wednesday, before Ben accepts, she tells him it is withdrawn. Is she generally free to do that? What changes if Ben had paid her $5 to hold it?

> [!check]- Answer & Why  
> **Without the $5, generally yes.** Ben has not accepted, and the promise to hold the offer open is itself a bare promise.
>
> **With the $5, generally no.** The holding promise is now part of an exchange, so it binds, even though the laptop sale has not yet formed.
>
> Some civil-law systems and international sales rules differ and may hold Ria to the stated period without payment.

> [!question] 2. Discrimination  
> Which exchange forms a deal?
>
> - **A.** "I'll give you my old phone next week." / "Amazing, thanks!"
> - **B.** "My phone is yours for $60." / "Yes."
> - **C.** "My phone is yours for $60." / "Yes, if you include the charger."

> [!check]- Answer & Why  
> **Only B.** A lacks exchange. C changes the terms, so it is a counteroffer, and the other person still has to agree to include the charger.

> [!question] 3. Novel transfer  
> Over the fence, Cam says, "Pay me $3,000 and you can cross my yard to reach your garage, permanently." Dee says, "Done." Nothing is written. Dee then spends $400 on paving materials, and Cam changes his mind. Is there an enforceable right to cross? Who carried the $400 risk, and what was the cheapest protection?

> [!check]- Answer & Why  
> **Generally no enforceable easement.** There was offer, acceptance and exchange, but this is a right in land, and the writing requirement is not met.
>
> **Dee carried the risk**, even after saying "Done." Her cheapest protection was to get a signed writing **before** spending.
>
> Some systems give relief to a person who has relied heavily on a spoken land deal, but that is an exception with its own conditions, not something to count on.

> [!question] 4. Spiral link: gains from exchange  
> Ben would pay at most $180, yet he agrees to buy for $200. Ria would accept $150. Is there consideration? Is there surplus?

> [!check]- Answer & Why  
> **Consideration: yes.** A laptop is promised for money. Courts generally do not rescue someone just for agreeing to a high price.
>
> **Surplus: yes, $30** $(180 - 150)$. Ria gains $50, while Ben loses $20 measured against his own limit: $50 - 20 = 30$.
>
> Consideration asks whether something was exchanged. Surplus asks whether the two together are better off. A deal can create joint gain and still leave one side worse off.

---

### Retention Anchors

**Primitives**

- **Offer:** terms that a plain "yes" can close.
- **Acceptance:** a matching, communicated "yes."
- **Consideration:** something given or promised in return.
- **Writing requirement:** an extra condition for certain deals, including many involving land.

**Causal edges**

- Counteroffer → old offer dies.
- Before acceptance → each side bears the risk that the other walks.
- Acceptance + exchange (+ writing if required) → walking away can carry a legal consequence.
- Cost of suing above likely recovery → a binding promise may go unenforced.

**Refuted**

- ✗ "Only signed formal documents are contracts." Many chats and spoken deals bind.
- ✗ "An accepted gift promise is a bargain." A "yes" gives nothing in return.
- ✗ "Stricter form rules mean more promises kept." They can also give people a way out.
- ✗ "Land ownership is one single right." Parts, such as a right to cross, can be granted separately.
