## How an Ordinary Market Is Supposed to Work

### Advance Organizer

This course will ask you to judge proposals about how health care should be paid for. Many of them quietly assume that buying health care is like buying apples: put a price on it, let people choose, and things will sort themselves out.

To test that assumption, you first need to know how buying apples is supposed to work.

A **market** is any setup where sellers offer things and buyers decide whether to pay for them. It can be a street stall, a website or a pharmacy counter. This unit answers three questions:

| Question | Idea you will build |
| --- | --- |
| What does a price tell people? | **Price as a signal** |
| What do people do when it changes? | **Demand and supply response** |
| What must be true for this to work well? | **An informed buyer who can walk away** |

---

> [!question] Entry Prediction  
> At your usual market, apples go from $1.00 each to $1.50 each. Nothing you know of has changed about your money, your tastes or other fruit.
>
> Write down your guesses:
>
> 1. What will shoppers do?
> 2. What will apple sellers try to do?
> 3. Are the $1.50 apples better than last week's $1.00 apples?

> [!check]- Answer & Why
>
> 1. **Shoppers tend to buy fewer.** Each apple now costs more of their money, so some buy less, switch to bananas or skip fruit.
> 2. **Sellers tend to try to bring more.** Each sale now brings in more money, so it can be worth fetching apples from farther away or from storage.
> 3. **You cannot tell from the price.** The apples might be better, the same or worse. You would have to check them.
>
> If you answered "yes, better" to question 3, hold on to that thought. We test it below.

---

### Intuition to Formalism

#### Step 1: Concrete scene

A market has several fruit stalls. In a normal week, apples cost $1.00, shoppers buy 200 a day, and sellers bring 200 a day. Then the price becomes $1.50.

**Maria, a shopper,** usually buys 6 apples for $6. They would now cost $9. She buys 3 apples and some bananas. She does not need to know *why* apples cost more. The price alone tells her that apples now take more of her money.

**Ben, a seller,** sees that each apple now brings in $1.50. A farm farther away was not worth the trip at $1.00. At $1.50, it may be.

This is **price as a signal**: a short message that reaches many people at once and gives each a reason to change what they do. Nobody has to order Maria to buy less or Ben to bring more.

#### Step 2: Picture it

```mermaid
flowchart TD
    P["Apple price rises<br/>(everything else unchanged)"]
    P --> B["Buyer reads:<br/>each apple costs me more"]
    P --> S["Seller reads:<br/>each sale brings me more"]
    B --> B2["Tends to buy fewer<br/>or switch to other fruit"]
    S --> S2["Tends to offer more apples,<br/>given time to get them"]
```

The two sides read the same number and move in **opposite directions**.

- **Demand** is how much buyers are willing and able to buy at each price.
- **Supply** is how much sellers are willing and able to offer at each price.

#### Step 3: Worked example with numbers

A week later, sellers have had time to respond.

|  | Before | After | Percent change |
| --- | --- | --- | --- |
| Price per apple | $1.00 | $1.50 | +50% |
| Apples buyers want per day | 200 | 140 | −30% |
| Apples sellers bring per day | 200 | 260 | +30% |

**Step A: Find the price change.** $(1.50 - 1.00) \div 1.00 = 0.50$, a rise of 50%.

**Step B: Read the buyers.** $(140 - 200) \div 200 = -0.30$. Buyers want 30% fewer because each apple costs them more.

**Step C: Read the sellers.** $(260 - 200) \div 200 = 0.30$. Sellers bring 30% more because each sale brings in more.

**Step D: Compare the two.** $260 - 140 = 120$ apples are left unsold each day. Sellers holding apples that may spoil have a reason to lower the price.

So a price is not fixed just because one seller announced it. What buyers actually do can push it to change.

#### Step 4: Now you finish it

> [!question] Faded Example 1  
> Bananas fall from $0.50 to $0.40. Buyers now want 360 a day instead of 300. After adjusting, sellers bring 240 a day instead of 300.
>
> - Percent change in price: **given**, $(0.40 - 0.50) \div 0.50 = -20\%$
> - Percent change in what buyers want: **you**
> - Percent change in what sellers bring: **you**
> - Unsold bananas, or unmet wants? How many? **you**
> - Which way is the price likely to be pushed? **you**

> [!check]- Answer & Why
>
> - Buyers: $(360 - 300) \div 300 = +20\%$. A lower price means each banana costs them less, so they want more.
> - Sellers: $(240 - 300) \div 300 = -20\%$. Each sale brings in less, so some trips are no longer worth making.
> - Unmet wants: $360 - 240 = 120$ bananas a day. Buyers want them at this price, but they are not there.
> - The price is likely to be pushed **up**. Sellers run out early and see they could charge more.

#### Step 5: The general rule

With everything else held the same:

| When price... | Buyers tend to want... | Sellers tend to offer... |
| --- | --- | --- |
| rises | less | more |
| falls | more | less |

"Tend to" matters. These are usual patterns, and the *size* of the response varies. Someone may cut back sharply on one brand of snack but hardly at all on salt.

---

### First-Principles Mechanism

#### Why does the price change behavior?

**Buyers** have limited money. Paying more for apples leaves less for everything else. So at a higher price, fewer apples seem worth what must be given up.

**Sellers** face costs for growing, hauling and storing. Some apples cost more than others to get to the stall. At $1.00, only the cheaper ones are worth bringing. At $1.50, costlier ones become worth it too.

#### Boundary condition: why did the price rise?

The rule above asks what people do when only the price differs. In real life, something *caused* the price to move, and that cause matters.

| Cause | Price | Apples actually sold, compared with before |
| --- | --- | --- |
| A storm destroys part of the crop | Up | Fewer, because there are fewer to sell |
| A health craze makes apples popular | Up | Can be **more**, because people now want apples more than they did |

The craze does not break the rule. It changes how much people want apples in the first place. Even during the craze, a higher price would put off some buyers who would have bought at a lower one.

Time matters too. Sellers cannot grow a new apple tree by Friday.

#### What the buyer must know and be free to do

Maria's choice only means something if she can judge the deal and refuse it.

```mermaid
flowchart TD
    K1{"Does she know the price<br/>before committing?"}
    K1 -->|yes| K2{"Can she judge<br/>what she is getting?"}
    K2 -->|yes| K3{"Does she know<br/>the other options?"}
    K3 -->|yes| F{"Can she say no, wait<br/>or go elsewhere safely?"}
    F -->|yes| W["Her choice can reward good deals<br/>and reject bad ones"]
    K1 -->|no| X["The price check is weakened"]
    K2 -->|no| X
    K3 -->|no| X
    F -->|no| X
```

This is the **informed buyer who can walk away**:

1. **Know the price** before agreeing.
2. **Know the product**, well enough to judge what it is and whether it is any good.
3. **Know the options**, such as other sellers, other products or buying nothing.
4. **Be free to walk away**, without serious harm, pressure or a deadline that forces a yes.

One piece of fine print: this simple picture also assumes the person choosing is the person paying. If someone else pays, the price may barely affect the choice.

Why does walking away matter so much? A seller who overcharges or sells bruised apples loses Maria to the next stall. Remove her ability to leave, and that seller can keep the high price or poor apples with far less to lose.

---

### Misconception: "A higher price always means higher quality"

> [!question] Predict  
> Two stalls sell apples picked from the same farm on the same day. The stall beside the bus station charges $1.60. The stall two streets away charges $1.10. Which apples are better?

> [!check]- Answer & Why  
> **Neither, based on what you were told.** They have the same source and picking date. The bus station stall may charge more because rushed travelers have less chance to compare, or because its rent is higher. You would need to inspect the apples to find any difference, such as bruising from handling.

**Refute.** A price can rise because of a storm, a craze, high rent, a famous brand name or a lack of nearby sellers. None of these makes an apple taste better. After a storm, you might even pay more for worse apples.

The pharmacy offers another case. A **generic** medicine is one usually sold under its ingredient name instead of a company's brand name. Where a regulator approves generics properly, they must contain the same active ingredient at the same strength and be shown to act comparably in the body. They often cost much less.

**Repair.** Price tells you **what you must give up**. It may hint at what is scarce or wanted. It *sometimes* goes along with quality, but quality needs its own evidence.

---

### Contrasting Cases

Run each case through the same four checks.

| Case | Knows price? | Can judge product? | Knows options? | Can walk away? |
| --- | --- | --- | --- | --- |
| **A.** Apples, several stalls, posted prices | Yes | Mostly, by looking | Yes | Yes |
| **B.** Water from the only seller, hot day, long queue for a bus, no tap | Yes | Mostly | Yes, there are none nearby | Hardly |
| **C.** Familiar pain reliever, two brands on a pharmacy shelf, pharmacist available | Yes | Fairly well, from the label and advice | Yes | Usually |
| **D (non-example).** Unconscious person taken for emergency care | No | No | No | No |

- **A** is close to the ordinary market.
- **B** shows that knowing the price is not enough. With no other seller and a real need, refusing is costly.
- **C** shows that some health purchases come fairly close to the ordinary market.
- **D** fails every check. A price may appear on a bill later, but it cannot guide a choice the patient never made.

The lesson is **not** "health care is never a market," and it is not "health care is just another market." Check each purchase, one condition at a time.

> [!question] Faded Example 2  
> At a clinic, a patient is told, "You need this blood test." No price is mentioned. The patient does not know what the test looks for. The visit is not an emergency.
>
> Check 1 is done for you: **Knows price? No.** Complete checks 2 to 4, then name one change that would help.

> [!check]- Answer & Why
>
> - **Can judge product? No.** The patient does not know what the test is for or whether it is needed.
> - **Knows options? Not as described.** Waiting, going elsewhere or declining have not been discussed.
> - **Can walk away? Partly.** There is no emergency, but someone worried and relying on the clinic may find it hard to refuse.
>
> A helpful change is to state the price and explain what the test is for, what could happen without it and what other choices exist. A posted price alone would fix only check 1.

---

### Exit Check

Answer from memory before opening each solution.

> [!question] 1. Mechanism recall  
> The price of eggs rises and nothing else changes. What do buyers and sellers tend to do, and why? Then list what a buyer must know and be free to do.

> [!check]- Answer & Why  
> Buyers tend to want fewer eggs because each one takes more of their money. Sellers tend to offer more, given time, because each sale brings in more and costlier ways of supplying eggs become worthwhile.
>
> The buyer needs to know the **price**, the **product** and the **options**, and be **free to walk away**.

> [!question] 2. Discrimination  
> Which situation gives the buyer more power to reject a bad deal?
>
> - (a) A haircut shop with a posted price, on a street with four other shops
> - (b) A tow truck called to a car stuck on a dark road, with the price revealed after towing

> [!check]- Answer & Why  
> **(a).** The price is known in advance and other shops are close. In (b), the price comes after the service and waiting for another truck may be unsafe. Both involve paying money, but only (a) lets the buyer compare and refuse before committing.

> [!question] 3. Novel transfer  
> A town proposes: "Let clinics charge what they like. Patients will shop around, so prices will stay fair." The town has one clinic, it posts no prices, and many visits are urgent. Judge the claim.

> [!check]- Answer & Why  
> The claim is **not supported** by these conditions. Patients cannot shop around with one clinic, cannot compare unposted prices and may be unable to wait. The proposal relies on a buyer who can walk away, and many of these patients cannot.
>
> This does not show that every price at the clinic *will* be unfair. It shows that shopping around cannot be counted on to prevent it.

> [!question] 4. Misconception check  
> A friend says, "This $12 vitamin must be better than the $4 one. It costs three times as much." What do you reply?

> [!check]- Answer & Why  
> "The price shows it costs three times as much, not that it works three times as well or better at all." Compare the ingredients and amounts on the labels, check for trustworthy quality testing and ask whether you need the vitamin in the first place. Price is not evidence of benefit.

> [!question] 5. Spiral link: percent change and absolute difference  
> Apples rise from $1.00 to $1.50. A phone rises from $200 to $210. Which has the larger percent change? Which takes more extra money for one purchase?

> [!check]- Answer & Why  
> The apple has the larger **percent change**: 50% against 5%. The phone has the larger **absolute difference**: $10 against $0.50. A dramatic percentage can describe a small amount, so ask for both.

---

### Retention Anchors

**Primitives**

- **Price as a signal:** a short message about what a buyer must give up and what a seller can get.
- **Demand:** how much buyers are willing and able to buy at each price.
- **Supply:** how much sellers are willing and able to offer at each price.
- **Walk-away power:** the real ability to refuse, wait or go elsewhere.

**Causal edges** (with everything else unchanged)

- Price up → buyers tend to want less.
- Price up → sellers tend to offer more, given time.
- Buyer can judge and refuse → bad deals are harder to sustain.

**Buyer's checklist:** price, product, options, freedom to walk away. Then ask whether the chooser is also the payer.

**Refuted:** "Higher price always means higher quality." Check quality separately.
