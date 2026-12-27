## Owned, Owed, and Left Over

### Advance Organizer

In the first unit you saw who puts money into a business: **lenders**, who are promised their money back plus interest, and **owners**, who keep what is left.

This unit answers the next question: **how much is left?**

You will make two lists for a food cart, what it holds and what it owes, and work out the owner's share from them. Later work in this course, including spotting numbers that look suspicious, depends on reading these two lists correctly.

> [!question] Entry Prediction  
> Maya runs a food cart. She took a bank loan to help start it. Today she takes $1,000 from her cash box and pays back $1,000 of that loan.
>
> Does her own share of the business **go up, go down, or stay the same**? Commit to an answer and a reason before reading on.

> [!check]- Answer & Why  
> **It stays the same.** The cart has $1,000 less money, but it also owes $1,000 less. The two changes cancel. If you said "down", you probably followed the money leaving the box and not the debt disappearing with it. Worked Example 1 shows this line by line.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: The concrete cart

Maya has a wheeled cart, a cooler, a stock of ingredients, and some money in a cash box. She also has two unpaid promises: a bank loan, and a bill from her ingredient supplier, who let her take goods on credit.

#### Step 2: Two labeled lists

Each item is listed at a dollar amount. For the things she bought, we use what they cost.

| What the cart **holds** | Amount | What the cart **owes** | Amount |
| --- | --- | --- | --- |
| Cart | $5,000 | Bank loan | $3,000 |
| Cooler | $1,500 | Unpaid supplier bill | $500 |
| Ingredients | $400 |  |  |
| Money in cash box | $1,600 |  |  |
| **Total held** | **$8,500** | **Total owed** | **$3,500** |

If the cart's things covered exactly these amounts, $3,500 of the $8,500 would be spoken for by the bank and the supplier. The rest is Maya's:

$$
\$8{,}500 - \$3{,}500 = \$5{,}000
$$

#### Step 3: The picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 225" width="100%" role="img" aria-label="Maya's cart: things held, and claims on them (svg_diagram)" font-family="sans-serif" font-size="12">  
<title>Maya's cart: things held, and claims on them (svg_diagram)</title>  
<text x="20" y="18" fill="currentColor" font-size="14" font-weight="bold">Things the cart holds: $8,500</text>  
<rect x="20" y="28" width="329.4" height="40" fill="`#2f6f8f`" />  
<rect x="349.4" y="28" width="98.8" height="40" fill="`#3d7f99`" />  
<rect x="448.2" y="28" width="26.4" height="40" fill="`#62a6c0`" />  
<rect x="474.6" y="28" width="105.4" height="40" fill="`#1f5169`" />  
<text x="184.7" y="53" fill="`#ffffff`" text-anchor="middle">Cart $5,000</text>  
<text x="398.8" y="53" fill="`#ffffff`" text-anchor="middle">Cooler $1,500</text>  
<text x="527.3" y="53" fill="`#ffffff`" text-anchor="middle">Cash $1,600</text>  
<line x1="461.4" y1="68" x2="461.4" y2="77" stroke="currentColor" />  
<text x="461.4" y="90" fill="currentColor" text-anchor="middle">Ingredients $400</text>  
<text x="20" y="120" fill="currentColor" font-size="14" font-weight="bold">Who has a claim on that $8,500</text>  
<rect x="20" y="130" width="197.6" height="40" fill="`#9a4d3a`" />  
<rect x="217.6" y="130" width="32.9" height="40" fill="`#b8694f`" />  
<rect x="250.5" y="130" width="329.5" height="40" fill="`#3f7d4e`" />  
<text x="118.8" y="155" fill="`#ffffff`" text-anchor="middle">Bank loan $3,000</text>  
<text x="415.2" y="155" fill="`#ffffff`" text-anchor="middle">Left over for Maya $5,000</text>  
<line x1="234" y1="170" x2="234" y2="181" stroke="currentColor" />  
<text x="234" y="195" fill="currentColor" text-anchor="middle">Supplier $500</text>  
<text x="20" y="216" fill="currentColor">Red parts are owed. The green part is the remainder.</text>  
</svg>

Notice that the green part does not line up with any one item. It is not "the cash" or "the cart".

#### Step 4: The abstract rule

Now name the three pieces.

- An **asset** is something of value that the business holds or is owed, and expects to use or turn into money. The cart, the cooler, and a customer's written promise to pay are assets.
- A **liability** is something the business owes to someone else: money, goods, or work it is bound to hand over. The bank loan and the supplier bill are liabilities.
- **Equity** is the owner's leftover claim: what remains after liabilities are subtracted from assets.

$$
\text{equity} = \text{assets} - \text{liabilities}
$$

A **claim** here means a right to value. A liability is someone else's claim. Equity is the owner's.

---

### First-Principles Mechanism & Misconceptions

#### Why the owner gets the remainder

The lender's claim is **set by a promise**. If Maya owes $3,000, a broken cooler does not turn that into $2,000, and a good month does not turn it into $4,000. Interest is extra, at whatever was agreed.

The owner was promised no fixed amount. So when the value of the assets changes and the promises do not, the whole change lands on equity.

That gives a three-step method for any event:

```mermaid
flowchart TD
    E["An event happens"] --> H["Step 1: How did total assets change?"]
    E --> O["Step 2: How did total liabilities change?"]
    H --> D["Step 3: Asset change minus liability change"]
    O --> D
    D --> Z["Result is zero: equity is unchanged"]
    D --> N["Result is negative: equity falls"]
    D --> P["Result is positive: equity rises"]
```

#### Worked Example 1: Repaying $1,000 of the loan

| Item | Before | Change | After |
| --- | --- | --- | --- |
| Money in cash box | $1,600 | −$1,000 | $600 |
| Total assets | $8,500 | −$1,000 | $7,500 |
| Bank loan | $3,000 | −$1,000 | $2,000 |
| Total liabilities | $3,500 | −$1,000 | $2,500 |
| **Equity** | **$5,000** | **$0** | **$5,000** |

1. **Assets fall by $1,000** because the money is no longer in the box.
2. **Liabilities fall by $1,000** because that part of the promise has been kept.
3. **Equity is unchanged** because $7,500 − $2,500 is still $5,000.

#### Worked Example 2: The cooler is ruined

Start again from Maya's original lists. The cooler is destroyed, it cannot be repaired or sold, and nobody will pay her for it.

| Item | Before | Change | After |
| --- | --- | --- | --- |
| Cooler | $1,500 | −$1,500 | $0 |
| Total assets | $8,500 | −$1,500 | $7,000 |
| Total liabilities | $3,500 | $0 | $3,500 |
| **Equity** | **$5,000** | **−$1,500** | **$3,500** |

1. **Assets fall by $1,500** because the cooler no longer has value to the business.
2. **Liabilities do not change** because no promise was cancelled. Even if the bank loan paid for that cooler, the loan is still owed.
3. **Equity falls by $1,500**, so the owner absorbs the whole loss.

#### Your turn: faded examples

> [!question] Faded Example 1  
> From the original lists, Maya borrows $2,000 more and puts it in the cash box.
>
> Total assets become $10,500. Total liabilities become ____. Equity becomes ____.

> [!check]- Answer & Why  
> Liabilities become **$5,500** and equity stays **$5,000**. The new money is matched by a new promise to return it. Borrowing makes the cart hold more without making Maya's share any bigger.

> [!question] Faded Example 2  
> From the original lists, Maya pays the bank $60 of **interest**, the fee for borrowing. It comes out of the cash box and was not already listed as owed. The loan itself stays at $3,000.
>
> Find total assets, total liabilities, and equity.

> [!check]- Answer & Why  
> Assets are **$8,440**, liabilities are **$3,500**, equity is **$4,940**. Money left, but no listed debt got smaller. Compare this with Worked Example 1: repaying the **borrowed amount** leaves equity alone, while paying the **fee for borrowing** reduces it.

#### Misconception 1: "Equity is a pot of cash set aside for the owner"

**Predict.** Maya's equity is $5,000. Can she open the cash box and take out $5,000?

**Refute.** No. The box holds $1,600. No other box holds the rest.

**Repair.** Equity is a **result of subtraction**, not an object. It is a claim on the collection as a whole, and that value may be sitting in a cart or a cooler. A business can have large equity and very little money available to spend.

#### Misconception 2: "Repaying a loan makes the owner poorer"

**Predict.** After handing $1,000 to the bank, is Maya $1,000 worse off?

**Refute.** Worked Example 1 shows equity at $5,000 both before and after.

**Repair.** She gave up $1,000 of money and got rid of $1,000 of debt. She does have less money for buying ingredients, which can matter a great deal. But having less money in the box and having a smaller share are different things.

#### Where the rule needs care

- **The remainder can be negative.** If assets are $3,000 and liabilities are $3,500, equity is −$500: the cart's assets fall $500 short of its debts. Whether the owner must cover that personally depends on how the business is legally set up.
- **Equity is not a sale price.** The cart is listed at $5,000, but a buyer might offer more or less for it, or for the whole business.
- **Not everything useful is listed.** Maya's cooking skill may bring customers back, but it does not appear as an item on her list of assets.

---

### Contrasting Cases

#### Three carts

| Cart | Assets | Liabilities | Equity | Equity after losing $1,500 of assets |
| --- | --- | --- | --- | --- |
| Maya | $8,500 | $3,500 | $5,000 | $3,500 |
| Ben | $12,000 | $10,500 | $1,500 | $0 |
| Lia | $4,000 | $0 | $4,000 | $2,500 |

Ben's cart holds the **most**, yet his equity is the **smallest**. A large collection of equipment says little about the owner's share until you see what is owed. The same $1,500 loss that Maya and Lia survive with room to spare wipes out Ben's entire share.

#### Same $500, different effects

Each row is a separate event.

| Event | Assets | Liabilities | Equity |
| --- | --- | --- | --- |
| Borrow $500 from a bank | +$500 | +$500 | no change |
| Maya adds $500 of her own savings | +$500 | no change | +$500 |
| Buy a $500 grill with cash box money | no change | no change | no change |
| Buy a $500 grill, pay the seller later | +$500 | +$500 | no change |
| $500 is stolen and not recovered | −$500 | no change | −$500 |

In row 3, one asset (money) is swapped for another (a grill), so the total does not move.

#### Non-example

A bank **offers** to lend Maya $5,000, and she has not accepted. This is neither an asset nor a liability. She holds no new money and owes nothing. An offer changes none of the totals.

---

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> Why does a ruined cooler lower the owner's equity but leave the bank loan unchanged?

> [!check]- Answer & Why  
> The loan is a promise to return a set amount, and damaging an item does not change that promise. The owner's claim is only what remains after debts. Assets fell and liabilities did not, so the remainder fell by the full amount.

> [!question] 2. Discrimination  
> Label each as **asset**, **liability**, **equity**, or **none**:  
> (a) a caterer's customer still owes the cart $200  
> (b) the cart still owes its gas seller $200  
> (c) a cousin says he might buy $200 of food someday  
> (d) what remains for the owner after debts are subtracted

> [!check]- Answer & Why  
> (a) **Asset**: the cart is owed money. (b) **Liability**: the cart owes money. (c) **None**: a "might" creates no item held and no promise to pay. (d) **Equity**: the leftover claim. The test for (a) and (b) is the direction of the promise.

> [!question] 3. Novel transfer  
> A laundry shop holds washers ($6,000), soap ($200), money ($900), and a hotel's promise to pay $100. It owes a $4,000 loan and a $300 electricity bill.
>
> First find equity. Then the shop pays the electricity bill. After that, a washer listed at $2,000 burns out and is worthless. Find equity after each event.

> [!check]- Answer & Why  
> **Start:** assets $7,200 − liabilities $4,300 = **$2,900**.  
> **Bill paid:** assets $6,900 − liabilities $4,000 = **$2,900**. Money and debt fell together.  
> **Washer lost:** assets $4,900 − liabilities $4,000 = **$900**. An asset fell and no debt did.

> [!question] 4. Spiral link: lenders and owners  
> Continue from question 3. The shop then loses another $1,500 of assets. What is equity now, and what does this mean for the lender who was promised $4,000?

> [!check]- Answer & Why  
> Assets are $3,400 and liabilities are still $4,000, so equity is **−$600**. The owner's share absorbed losses first, which follows from the owner keeping only what is left. Once that share is used up, the lender is at risk: the promise is still $4,000, but the shop's listed assets cover only $3,400. This is why a lender cares how large the owner's share is.

---

### Retention Anchors

**Primitives**

- **Asset:** value the business holds or is owed.
- **Liability:** what the business owes others.
- **Equity:** assets minus liabilities, the owner's leftover claim.

**Causal edges**

- Borrow money → assets up, liabilities up → equity unchanged.
- Repay the borrowed amount → assets down, liabilities down → equity unchanged.
- Pay interest not already listed as owed → assets down → equity down.
- Lose or ruin an asset → assets down, liabilities unchanged → equity down.
- Owner adds own money → assets up, liabilities unchanged → equity up.

**Refuted misconceptions**

- ✗ Equity is a pot of cash. ✓ It is a remainder, possibly tied up in equipment.
- ✗ Repaying a loan makes the owner poorer. ✓ Money and debt fall by the same amount.
- ✗ More assets means a bigger owner's share. ✓ Subtract liabilities first.
