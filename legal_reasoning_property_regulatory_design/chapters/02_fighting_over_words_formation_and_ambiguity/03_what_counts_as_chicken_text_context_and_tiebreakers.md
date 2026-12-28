## What Counts as 'Chicken'? Text, Context, and Tie-Breakers

### Advance Organizer

**Where you are:** Chapter 2, Fighting Over Words. In *Two Ships Named Peerless*, you diagnosed *why* words split into two meanings. In *The Last Tenant's Case and Yours*, you saw that an old decision guides a new one only when the facts that mattered match.

**Problem solved here:** Two sides signed the same words and read them differently. Which reading is likely to win, and what new fact would change your answer?

**Three tools you will add:**

| Tool | Plain meaning |
| --- | --- |
| **Ordinary meaning** | What a typical reader would take the words to say in this setting |
| **Context evidence** | How these two dealt before (**past dealings**), or what people in this line of business regularly mean (**trade usage**) |
| **Reading against the drafter** (Latin: *contra proferentem*) | If doubt remains, choose the reading that hurts the side that wrote the words |

> [!question] Entry Prediction  
> A Swiss buyer orders "chicken" from a New York seller. The buyer expects young birds for frying. For the heavier size, the seller ships older stewing birds, which are cheaper. A dictionary allows both meanings.
>
> Who wins? Name the **one** extra fact you would most want.

> [!check]- Answer & Why  
> In the real case, the **seller** won. Useful facts to ask for include the agreed price, whether the seller knew the trade's habits, and what was said before signing.
>
> "The buyer wanted young birds" is not enough. The question is what the seller knew or should have known the buyer meant. If you predicted from the dictionary alone, notice that it could not separate the two readings.

---

### Concrete-to-Abstract Model

#### The case

This is *Frigaliment v. B.N.S.* (1960), a US federal court decision. The dictionaries offered both meanings, so the judge had to look further. [leagle](https://leagle.com/decision/1960306190fsupp1161291)

| Evidence | What it showed | Which way it pushed |
| --- | --- | --- |
| Dictionary | Both meanings exist | Neither |
| Trade witnesses | They disagreed about what "chicken" meant | No clear winner |
| Seller's experience | New to the poultry trade [quimbee](https://www.quimbee.com/cases/frigaliment-importing-co-v-b-n-s-international-sales-corp/variants/studies-in-contract-law-by-ayres-10th-ed) | Seller: a trade habit is harder to pin on a newcomer |
| Government poultry rules | Stewing birds were listed as a class of chicken [studicata](https://studicata.com/case-briefs/case/frigaliment-importing-co-v-b-n-s-int-l-sales) | Seller |
| Price | 33¢ a pound, when young birds sold for 35¢ to 37¢ [quimbee](https://www.quimbee.com/cases/frigaliment-importing-co-v-b-n-s-international-sales-corp/variants/studies-in-contract-law-by-ayres-10th-ed) | Seller |

The price clue is worth calculating. The first contract included 75,000 pounds of the heavier birds. Buying young birds at 35¢ to 37¢ and reselling at 33¢ would lose 2¢ to 4¢ a pound:

$$
75{,}000 \times \$0.02 = \$1{,}500 \qquad 75{,}000 \times \$0.04 = \$3{,}000
$$

A seller is unlikely to knowingly promise a sure loss of $1,500 to $3,000. So the price makes the buyer's reading less believable.

The result was narrow. The court found the word ambiguous, and the buyer had not proved its narrower meaning. The buyer was the one asking for money, so it had to tip the scales. It did not. The court never ruled that "chicken" always includes stewing birds. [Wikipedia](https://en.wikipedia.org/wiki/Frigaliment_Importing_Co._v._B.N.S._International_Sales_Corp.)

#### The structure

This diagram is a study aid showing a sensible order of questions. Courts do not all follow a fixed sequence.

```mermaid
flowchart TD
    A["Disputed words"] --> B{"Two reasonable readings?"}
    B -- "No" --> C["The only reasonable reading wins"]
    B -- "Yes" --> D{"Did both sides actually share one meaning?"}
    D -- "Yes" --> E["Shared meaning wins"]
    D -- "No" --> F{"Did only one side know, or have reason to know, the other's meaning?"}
    F -- "Yes" --> G["The unaware side's reading wins"]
    F -- "No or unclear" --> H["Weigh ordinary meaning, context, purpose"]
    H --> I{"Clear winner?"}
    I -- "Yes" --> J["That reading wins"]
    I -- "No" --> K{"Did one side write the words?"}
    K -- "Yes" --> L["Read against the writer"]
    K -- "No" --> M["Side that must prove its case loses, or as in Peerless there may be no deal"]
```

#### Ranking the context clues

When the clues clash and cannot be read together, US sales law ranks them. The written terms come first, followed by: [nebraskalegislature](https://nebraskalegislature.gov/laws/ucc.php?code=1-303)

1. conduct **during this deal**
2. conduct in **earlier deals** between the same two parties
3. **trade usage**

The closer a clue is to these two people and these words, the more it counts. A trade habit can bind someone who knows it or ought to know it, so it has to be proved, including its reach to that person. [legis.la.gov](https://legis.la.gov/legis/LawPrint.aspx?d=409484)

#### Why read against the writer?

The writer chose the words and could often have fixed them cheaply. In Chapter 1 terms, the writer is frequently the **cheapest risk avoider**. Putting the risk of doubt there gives an **incentive** to write "young frying chickens."

In ordinary business disputes, most courts treat this as a tie-breaker or last resort. It can carry more weight with take-it-or-leave-it forms, and some courts apply it early in insurance disputes. [studfile](https://studfile.net/preview/16831745/page:43/)[robinskaplan](https://robinskaplan.com/-/media/pdfs/resolving-ambiguities-in-insurance-policy-language-the-contra-proferentem-doctrine-and-the-use-of-extrinsic-evidence)

> **Invariant:** The likely winner is the reading a reasonable person would take from these words, knowing what each side knew or should have known about this deal. New evidence flips the result when it changes that knowledge or what the words sensibly do in the deal.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: the Saturday gate

Rosa, a market vendor, rents a storage unit. The company's printed form says: *"Gate access on business days."* The company now locks her out on Saturdays. Under her two earlier yearly rentals with the same company, using the same words, she came most Saturdays and staff let her in.

| Step | Reasoning | Why this step |
| --- | --- | --- |
| 1. Find the fork | "Business days" means Monday to Friday, **or** the days this business is open, including Saturday | If only one reading is reasonable, the later clues cannot rescue the other |
| 2. Ordinary meaning | Favors the company: the phrase usually means weekdays | Start with the words the parties chose |
| 3. Past dealings | Favors Rosa strongly: same firm, same words, repeated Saturday entry, known to staff | Both sides had reason to know what the phrase meant *between them* |
| 4. Purpose | Slightly favors Rosa: storage serves her Saturday trading, if the company knew about it | Purpose matters when the other side could see it |
| 5. Tie-breaker | The company wrote the form, so this also points to Rosa | Needed only if steps 2 to 4 leave real doubt |

**Prediction:** Rosa probably wins, mainly because of step 3.

**What would flip it?** At renewal, a staff member clearly told her, "Saturday access ends this year." She can no longer claim that the old habit shaped this agreement.

**A second limit:** If the form said "Monday to Friday only," past entry would have a much harder time changing such plain words.

**On the books versus in action:** Winning on paper does not open the gate on Saturday. Rosa must complain, and perhaps bring a claim. If that costs more than renting elsewhere, she may simply leave, and the company may keep using the words with others. A predicted reading tells you who should win **if** someone enforces it.

#### Faded practice: your turn

A gym's printed form says: *"Monthly fee includes all group classes."* The gym then charges Dev extra for boot camp. Local gyms commonly charge separately for boot camp. Dev has never joined a gym before.

Step 1 (fork): "All" means every class, **or** all standard classes.  
Step 2 (ordinary meaning): "All" favors Dev.

> [!question] Complete steps 3 to 5  
> 3. How much does the local habit count against Dev?  
> 4. Does the drafter tie-breaker matter, and which way does it point?  
> 5. Name one new fact that would likely flip the result.

> [!check]- Answer & Why  
> **3. Little.** Dev is new, and nothing shows he knew or should have known the habit. Without that, the gym cannot easily use it to narrow "all." This resembles the newcomer point in the chicken case.
>
> **4. It backs Dev.** The gym wrote the form. Dev's reading is already ahead, so the rule is support and is not the main reason.
>
> **5. For example:** before signing, Dev was handed a price list showing "Boot camp: extra fee." He then had reason to know the gym's meaning. A prior membership with this gym in which he paid extra for boot camp would also work.
>
> A fact showing only what the gym privately intended would **not** flip it.

#### Misconception repair

| Tempting belief | Why it fails | Better rule |
| --- | --- | --- |
| "Courts just look it up in a dictionary." | A dictionary may give two meanings. Trade talk can also differ: a lumber "two-by-four" is not sold measuring a full 2 by 4 inches. | A dictionary is a starting clue, weighed with the setting |
| "What I meant is what counts." | The other side cannot respond to a meaning it had no reason to see | What each side showed, knew, or should have known counts. A private meaning **both actually shared** can win |
| "Any dispute means the writer loses." | Disagreement alone does not make both readings reasonable | The tie-breaker needs doubt that survives the other clues |

> [!question] Precedent check  
> A new buyer argues: "*Frigaliment* proves a seller may always ship stewing birds under an order for 'chicken'." This time, the seller has sold in the poultry trade for 20 years, and the price is 37¢. Is that right?

> [!check]- Answer & Why  
> **No.** The old holding was that *that buyer* did not prove its meaning on *those facts*. Two facts that mattered have changed. An experienced seller is much more likely to know what buyers mean, and the price now fits young birds. These differences support **distinguishing** the old case. The new buyer still needs evidence of what "chicken" means in this deal.

---

### Exit Check (Production & Transfer)

> [!question] Part A: Explain the cause  
> Why can two contracts use the identical word and reach opposite results? Why does reading against the writer affect how people draft?

> [!check]- Answer & Why  
> The word is only one piece of evidence. Price, past conduct, trade knowledge and purpose change what a reasonable person in each deal would understand. Different knowledge can therefore produce different winners.
>
> The tie-breaker places the cost of leftover doubt on the writer. A writer who expects to bear it has a reason to add clearer words, when doing so costs less than the risk. It does not guarantee clear drafting, especially if disputes are rarely brought.

> [!question] Part B: A new land dispute  
> Ben writes and signs a grant giving neighbor Ana a right to cross his land "with farm vehicles." For six years, only her tractor and produce truck use it. Ana then opens a weekend event venue, and dozens of guests' cars cross. Ben objects.
>
> Predict the winner. Say whether the drafter tie-breaker decides it, name a fact that could change your answer, and say what may happen in practice.

> [!check]- Answer & Why  
> **Ben probably wins.** Guests' cars going to events are hard to call "farm vehicles." The purpose points to farm access, and six years of farm-only use fits that reading. This is the *No Vehicles in the Park* method: read the words with their purpose.
>
> **The tie-breaker likely does not decide it.** Ben wrote the grant, but writing it does not make a strained reading reasonable.
>
> **A possible flip:** when signing, both discussed Ana's plan for a farm stand and agreed that customers would drive in. That would support customers' cars **for the farm stand**. It would not automatically cover weddings or concerts.
>
> **In practice:** Ana may keep sending cars unless Ben acts. Ben would need to bring a claim, for example to have a court order the event traffic stopped. Cost, delay and neighbor relations may push them to bargain: Ana could pay for wider access if it is worth more to her than the burden is to Ben. Such a deal about land would generally need to be in writing.

---

### Retention Anchors

**Core primitives**

- **Ordinary meaning:** the usual reading in this setting, and the starting point.
- **Context evidence:** conduct in this deal, past dealings and trade usage.
- **Drafter tie-breaker:** leftover doubt counts against the writer.

**Causal edges**

- A side knew or should have known the other's meaning → that side has trouble insisting on its own.
- A price that makes one reading a sure loss → that reading becomes less believable.
- Closer, repeated dealings → usually more weight than a general trade habit.
- Writer bears doubt → incentive to draft more clearly.

**Boundary conditions**

- A trade habit may not reach a newcomer who had no reason to know it.
- Context has difficulty overriding plain, specific words.
- The tie-breaker cannot create a second reasonable reading.
- Legal systems and courts differ in how readily they look beyond the written words.
- A likely legal win changes little if nobody can afford to enforce it.

**Four-question recall:** What can the words mean? Who knew what? What fits this deal? If still tied, who wrote it and who must prove it?
