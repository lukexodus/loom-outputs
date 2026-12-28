## 'The Salesman Promised Free Repairs': What the Signed Paper Shuts Out

### Advance Organizer

You have asked two questions about deals so far. Did a promise bind? What do unclear words mean? In the last unit, "chicken" was settled using the text, context such as past dealings and trade usage, and tie-breakers.

This unit asks a question that comes before meaning: **which statements are part of the deal at all?**

| Question | Where you met it |
| --- | --- |
| Was there an offer, acceptance and exchange? | 'Deal, 200 for the Laptop' |
| What do the agreed words mean? | What Counts as 'Chicken'? |
| **Do words left off the signed paper still count?** | **This unit** |

The practical problem: people talk, then sign. The talk and the paper do not always match, and someone loses money on the difference.

The rules here are those of **common-law** systems (ones built heavily on past court decisions, as in the United States and England). Details differ between places, and other legal systems may answer differently.

### Entry Prediction

> [!question] Commit before reading on  
> Rosa buys a used motorbike from a dealer for $1,500. The salesman says, "Any repairs in the first year are free." Rosa signs a form that says nothing about repairs, but includes this line:
>
> *"This document is the entire agreement between the parties and replaces all earlier statements and promises."*
>
> In month 3 the gearbox fails. The repair costs $400, and the dealer refuses to pay.
>
> 1. Can Rosa make the dealer honor the spoken promise?
> 2. Who was carrying the repair risk from the moment she signed?

> [!check]- Answer & Why
>
> 1. **Usually no.** The form says it is the whole deal, and she wants to use the talk to *add* a term to it.
> 2. **Rosa was**, even if she believed the dealer was.
>
> One thing could change the picture: proof that the salesman *lied to get her signature*, for example that he knew the dealer never repaired anything for free. That is a different complaint from "keep your promise," and you will see why below.

### Intuition to Formalism

#### Concrete: two layers of the same sale

| Layer | What it contains | How easy to prove later? |
| --- | --- | --- |
| The talk | "Repairs are free for a year." | Hard. Two memories may differ. |
| The paper | Price, bike, signatures, "this is the entire agreement" | Easy. Both signed it. |

Rosa bought on the strength of both layers. A court may enforce only one.

#### Three terms you need

**Entire-agreement clause:** a sentence in a written deal saying that the paper is the whole deal. You may also see it called a *merger* or *integration* clause.

**Parol evidence rule** (limits on outside evidence): *evidence* is anything shown to a court to prove a fact. *Parol* means spoken, but the rule also reaches earlier emails, texts and drafts. When a writing is the parties' final version of the deal, things said or written before or during signing cannot be used to add to it or change it. An entire-agreement clause is strong proof that the writing is final. A court can find a writing final even without one.

**Exceptions for fraud or unclear terms:** outside evidence can still be used to explain unclear words, or to show that a signature was obtained by fraud.

**Fraud** here means all of these together:

- a false statement of fact,
- made knowingly (or without caring whether it was true),
- to get you to act,
- which you reasonably believed and acted on,
- and which harmed you.

A broken promise alone is **not** fraud. A promise is a lie only if the speaker never meant to keep it *when making it*.

#### Representational: the path of a statement

```mermaid
flowchart TD
    A["A statement that is not in the signed paper"] --> B{"Was it made after signing?"}
    B -- Yes --> C["This rule does not block it. Other rules still apply"]
    B -- No --> D{"Is the paper the final and full version of the deal?"}
    D -- No --> E["The statement may be proved as part of the deal"]
    D -- Yes --> F{"Why is the statement being offered?"}
    F -- "To add or change a term" --> G["Shut out. The person who relied carries the risk"]
    F -- "To explain an unclear word" --> H["Usually allowed, to fix the meaning"]
    F -- "To show a lie that got the signature" --> I{"Does the paper specifically say the signer relied on nothing outside it?"}
    I -- No --> J["Fraud claim can often go ahead"]
    I -- Yes --> K["Result depends on the place and the parties"]
```

#### Abstract: the invariant

> **A final writing shuts out earlier and same-time talk used to add or change terms. It does not automatically shut out talk used to explain unclear words or to expose fraud.**

The same sentence from the salesman can be blocked for one purpose and admitted for another.

#### Worked Example: Rosa, step by step

| Step | Question | Answer | Why this step matters |
| --- | --- | --- | --- |
| 1 | Before or after signing? | Before | The rule targets earlier and same-time statements. |
| 2 | Is the paper final? | Very likely | The clause says so. |
| 3 | What is the talk used for? | To add a repair duty | Adding is what the rule blocks. |
| 4 | Is any word in the paper unclear about repairs? | No, it is silent | There is no unclear word to explain. |
| 5 | Is there proof of a lie? | None yet | A refusal to pay does not show what the salesman intended earlier. |

**Result:** the promise is very likely unenforceable.

**Now price the risk.** Suppose that of 100 buyers of bikes like this, 30 need a $400 repair in year one.

$$
\frac{30 \times \$400}{100} = \$120 \text{ expected loss per buyer}
$$

Rosa may have felt she paid $1,500 for a bike *plus* cover worth about $120. She received the bike.

**Who could have avoided the problem cheaply?** Rosa could have said, "Write that on the form." That takes two minutes. If the salesman refuses, she has learned what the promise is worth before paying. The dealer could also avoid it by controlling what staff say.

#### Faded Example: the shortcut to the garage

Ben buys a house. Before signing, the seller says, "You can always drive across my lot next door to reach your garage." The signed sale contract has an entire-agreement clause and never mentions the lot. A year later the seller puts up a fence.

Steps 1 and 2 are done: the statement came **before** signing, and the paper is **very likely final**.

> [!question] Finish steps 3 to 5  
> 3. What is Ben using the statement to do?  
> 4. What would he need to show to use the fraud route?  
> 5. Who carried the risk, and what would have been the cheap fix?

> [!check]- Answer & Why  
> 3. **To add a right** to the deal: crossing the seller's other land. The rule blocks that. Rights over land also generally need to be in writing, which is a second obstacle.  
> 4. That the seller lied to get the sale, for example by already planning the fence while promising access. The fence alone does not prove this, since people change their minds.  
> 5. **Ben did.** The fix was to have the right of way written into the documents that transfer the land rights.
>
> Notice that "property" is not one single right. Ben got ownership of the house. The right to cross the neighboring lot is a *separate* right, and buying the first did not hand him the second. (Land law has some other routes to a right of way that do not depend on this promise. They are outside this unit.)

### First-Principles Mechanism & Misconceptions

#### Why would a court ignore something that was really said?

1. Spoken words are cheap to forget, misremember or invent once money is at stake.
2. A final writing lets both sides know what they are trading and set a price for it.
3. If any remembered sentence could reopen the deal, signing would settle little.

So the rule buys **predictability** and gives up some **fit**. It is **over-inclusive**: aimed at doubtful claims, it also shuts out promises that were truly made.

That creates a **loophole**. A seller can let staff make generous spoken promises, collect the sale, and point to the clause. The words of the rule are met, while its purpose of protecting the real deal is defeated. The fraud exception narrows this loophole but does not close it.

#### Two different doors

|  | Contract door | Fraud door |
| --- | --- | --- |
| The complaint | "Keep your promise." | "You tricked me into signing." |
| Blocked by a final writing? | Yes, for added or changed terms | Often not |
| Must prove a lie? | No | Yes |
| Possible remedy | Make the dealer do or pay what was agreed | Undo the sale or pay for the harm |

#### Misconception 1: "He said it before I signed, so it is part of the contract"

> [!question] Predict  
> A buyer of a farm dislikes an ice house across the road. The sellers, who control it, promise aloud to remove it if she buys. The written land sale contract says nothing about it. Does the buyer win?

> [!check]- Answer & Why  
> **Refute:** In the real case, *Mitchill v. Lath* (New York, 1928), she lost. The court found the promise too closely tied to the land sale to stand apart from the writing. The judges were not unanimous: one dissenting judge accepted the general rule but disagreed about how it applied to these facts.  
> [studicata](https://www.studicata.com/summaries/court-of-appeals-of-new-york/mitchill-v-lath-1928-7ch8uu)[cetient](https://cetient.com/case/3600087/mitchill-v-lath)  
> **Repair:** Timing before signature does not put a statement *into* the deal. For a final writing, it is the very thing that can put the statement *outside* it.

#### Misconception 2: "The entire-agreement clause even protects a liar"

> [!question] Predict  
> A dealer's form has only the standard sentence "This is the entire agreement." The salesman knowingly lied that the engine had just been rebuilt. Does the sentence end Rosa's fraud claim?

> [!check]- Answer & Why  
> **Refute:** Usually not. Delaware courts say that a standard clause of this kind does not say the signer relied on nothing else. In England, clear words are needed to remove liability for false pre-signing statements, and liability for fraudulent ones cannot be excluded.  
> [courts.delaware.gov +2](https://courts.delaware.gov/Opinions/Download.aspx?id=381500)  
> **Repair:** Separate two sentences that look alike.
>
> - *"This is the whole agreement"* says what the **terms** are.
> - *"I did not rely on any statement outside this paper"* attacks an **ingredient of fraud**: that you believed the statement and acted on it.
>
> **Limits:** The second sentence can defeat a fraud claim in some places, including New York when it is explicit and specific. Even the general clause is not always harmless. A 2025 report describes a Delaware ruling that it did block a fraud claim where the alleged lie directly clashed with a written term. Some states, such as Michigan, have also narrowed the fraud exception considerably. Consumer-protection statutes may give buyers further help, depending on the place. [2017 webinar litigating indemnities v2 +2](https://www.bclplaw.com/a/web/91886/3WHNV6/2017-webinar-litigating-indemnities-v2.pdf)

#### Misconception 3: "If an exception exists, Rosa is protected"

An exception on paper helps only if someone uses it and can prove the facts. Rosa must bring the claim.

Assume pursuing it costs her $90 in fees and lost time, which she does not get back. With only her memory, suppose 20 of 100 such claims succeed in winning $400:

$$
0.20 \times \$400 - \$90 = -\$10
$$

Suing loses money on average. With a saved message showing the salesman knew the truth, suppose 70 of 100 succeed:

$$
0.70 \times \$400 - \$90 = +\$190
$$

The legal rule is the same in both versions. **Proof changes what happens in practice.** A dealer who knows buyers rarely have proof may treat the exception as a small threat.

Nor would a stricter rule automatically produce better behavior. A rule that shut out *all* outside talk, lies included, would be very strict about evidence and would make lying to customers cheaper.

### Contrasting Cases

Each case uses a signed form with a general entire-agreement clause unless stated otherwise.

| Case | Statement | Purpose | Likely result | Who bears the risk of relying |
| --- | --- | --- | --- | --- |
| **A. Added term** | Before signing: "Repairs are free." Form is silent. | Add a duty | Shut out | Buyer |
| **B. Unclear term** | Form promises "one year of service." Salesman had said this includes parts. | Explain "service" | Usually admitted. The court still decides what the word means. | Shared until decided |
| **C. Lie about a fact** | "The engine was rebuilt last month," knowing it was not | Show fraud | Fraud claim can often go ahead | Seller, *if* the buyer proves it |
| **D. Specific no-reliance wording** | Two experienced companies sign "we relied on nothing outside this paper," then one alleges an outside lie | Show fraud | Often blocked in places such as New York and Delaware | Largely the signer |
| **Non-example** | Two weeks *after* signing: "Don't worry, we'll fix it free." | Create a new promise | The parol evidence rule does not apply | Depends on other rules |

The non-example is not an automatic win. Rosa gave nothing new in return for the later promise, so it may fail for lack of **exchange**. A form may also require later changes to be in writing.

In case B, if the unclear wording was written by the dealer and context does not settle it, **reading against the drafter** can help the buyer.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> Without looking up, state what a final writing shuts out, name two purposes for which outside talk may still come in, and say why the rule exists.

> [!check]- Answer & Why  
> It shuts out earlier or same-time statements used to **add or change terms**. Talk may come in to **explain unclear words** or to **show fraud**. The rule exists to make written deals predictable and to limit disputes built on memory. Its cost is that some real promises are lost.

> [!question] 2. Discrimination  
> A lease says "No pets" and "This lease is the entire agreement." Which is most likely to get through?
>
> - (a) Before signing, the landlord said, "A small dog is fine."
> - (b) Before signing, the landlord said, "The basement has never flooded," knowing it floods every year.
> - (c) Before signing, the landlord said, "I'll repaint before you move in."

> [!check]- Answer & Why  
> **(b).** It is a false statement about a past fact, offered to show fraud. The tenant must still prove the landlord knew, and that the tenant reasonably relied on it.
>
> (a) directly contradicts a written term, so it is shut out as a change. (c) tries to add a duty. A broken repainting promise would be fraud only if the landlord never intended to repaint.

> [!question] 3. Novel transfer  
> A small bakery leases an oven. The supplier's representative says, "If it breaks, we lend you a spare the same day." The signed form promises "prompt support" and has a general entire-agreement clause. Of 100 such bakeries, 15 have a breakdown, and each day without an oven costs $800. Assume each breakdown means one lost day if no spare arrives.
>
> Find the expected loss per bakery, say what the spoken words can and cannot be used for, and name the fix.

> [!check]- Answer & Why  
> Expected loss is $15 \times \$800 / 100 = \$120$ per bakery.
>
> The words probably **cannot add** a separate same-day spare duty. They may help **explain** the unclear, vague phrase "prompt support." That is not certain to deliver a same-day spare, so the bakery still carries much of the risk. A fraud claim needs proof that the supplier never meant to lend spares, or lied about an existing fact such as having spares in stock.
>
> **Fix:** write "replacement oven delivered the same day" into the form. This replaces an open-ended phrase with a bright line.

> [!question] 4. Spiral link: the laptop and the camera  
> You agree by chat to buy a laptop for $200. The seller writes, "Charger included." You both then sign a note: "Laptop sold for $200. This is the whole deal." No charger arrives.
>
> Was there a deal? Is the charger in it? As with the borrowed camera, who was best placed to prevent the loss?

> [!check]- Answer & Why  
> There was a deal: offer, acceptance and exchange. The charger message is earlier talk, and using it to add an item to a note that calls itself the whole deal will likely fail. Having the message in writing proves it was said, but **does not by itself get it past the rule**.
>
> Either side could have added two words, "with charger," at very little cost. The buyer had the clearest reason to check, and the rule in effect places the loss there. Whether that is fair when the seller wrote the note is a fair thing to argue. Finding the cheapest avoider informs that argument but does not decide the legal result.

### Retention Anchors

**Primitives**

- **Entire-agreement clause:** "this paper is the whole deal."
- **Parol evidence rule:** earlier or same-time talk cannot add to or change a final writing.
- **Openings:** unclear words and fraud.

**Causal edges**

- Final writing → spoken promise drops out → the person who relied carries the loss.
- Specific no-reliance wording → harder or impossible fraud claim in some places.
- Weak proof → low chance of winning → claim not brought → exception does little in practice.
- Write the promise down → less dependence on memory and exceptions.

**Refuted**

- ✗ "Everything said before signing is in the contract."
- ✗ "Standard boilerplate (copied stock wording) always excuses fraud."
- ✗ "A broken promise is fraud."
- ✗ "An exception on paper is protection in practice."

**One-line test:** *When was it said, is the paper final, what is the statement being used for, and can anyone prove it?*
