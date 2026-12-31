## Where Is It From? Rules of Origin

[Inference] This label covers the whole unit. The cited rules come from sources, but the screening steps, analogies and judgments are my own teaching synthesis. Countries C, V, W and M, "Agreement G", and all practice prices and rates are invented. None of it is a customs ruling or legal advice.

### Advance Organizer

You already know how to add up what a delivered item costs. This unit tests one line in that total, the **import duty** (the tax charged when goods enter a country).

We need three earlier ideas first:

- **Landed cost** is the full cost of getting one unit to its destination, including price, freight, insurance and duty.
- **Mapping past tier 1** means tracing parts upstream to find who supplies your suppliers.
- **Break-even tariff** is the duty rate at which two location choices cost the same.

A plan can get all of its arithmetic right and still use the wrong duty rate, because it guessed wrong about where the product is "from".

> [!question] Entry Prediction  
> A chip's circuits are fully built in South Korea. The chip is then cut, sealed into its protective package and tested in China, and shipped from China to the United States. For US import purposes, which country do you think it is from? Give your reason.

> [!check]- Answer & Why  
> **South Korea.** A US customs ruling on a chip with this route found that the work done in China did not substantially transform it, since the chip kept its identity and intended use.  
> [rulings.cbp.gov](https://rulings.cbp.gov/ruling/N350711?utm=)  
> The last country to touch or ship a product is not automatically where it is from.

### Chunked Structure & Dual Coding

#### 1. Start with a diverted box

A shipping lane closes. Your container from country C is rerouted, unloaded at a port in country V, loaded onto another ship and sent on with new shipping paperwork. Nothing is done to the goods.

```mermaid
flowchart LR
    A["Country C<br/>product is made"] --> B["Port in V<br/>box changes ships"]
    B --> D["Destination<br/>duty is charged"]
    A -. "origin travels with the goods" .-> D
```

The route, cost and arrival date changed. The product did not, so it is still from C.

**Country of origin** is the country that customs rules treat a product as coming from. In US rules, it is where a foreign article was made, produced or grown, and later work elsewhere changes it only by substantially transforming the article. [app.midpage.ai](https://app.midpage.ai/laws/cbp-cross-rulings/ny/y2020/n313340-a64b63)

Think of a birthplace: changing planes does not change it. The analogy breaks in one place, because enough manufacturing *can* give a product a new origin.

| Place in the story | Question it answers | Does it settle origin by itself? |
| --- | --- | --- |
| Seller's country | Whom do we pay? | No |
| Loading or transfer port | Which way did it travel? | No |
| Final assembly site | Where was it put together? | No |
| Site of the last substantial transformation | Where did it become this product? | Yes, under this test |

> [!question] Checkpoint 1  
> A trader in V buys finished lamps made in C, puts them in new boxes marked with the trader's name, and sells them onward. What is the likely origin?

> [!check]- Answer & Why  
> **C.** New boxes and a new seller change the paperwork and the commercial chain, but the lamp is the same lamp.

#### 2. Substantial transformation: did it become something new?

**Substantial transformation** means processing that turns inputs into a different article. US customs asks whether the result has a name, character or use distinct from the parts. [tariffwolf](https://tariffwolf.com/substantial-transformation-country-of-origin/)

In plain words:

- **Name:** would the trade now call it a different thing?
- **Character:** has its essential nature changed?
- **Use:** can it now do a different job?

These are clues weighed together on the facts, not a checklist where one tick always wins. Simple assembly, packing and labeling generally do not change origin. Complex assembly sometimes does. [shippingsolutionssoftware](https://shippingsolutionssoftware.com/blog/importing-basics-country-of-origin)

For chips, the ruling in your prediction is not alone. In another, wafers (thin discs carrying many finished circuits) made in the US were cut and packaged in China, and the origin remained the United States. An older 1990 ruling, however, did treat turning wafers into packaged chips as a substantial transformation. Check the facts of your own product. [rulings.cbp.gov](https://rulings.cbp.gov/ruling/n336272)[manufacturingmag](https://www.manufacturingmag.com/article/sk-hynix-indiana-hbm-packaging-plant-2029-analysis)

**Worked example: does the move earn a new origin?**

The destination charges an extra 25% duty on goods originating in C, and nothing extra on V. Assume no other duty, and that duty is charged on the price paid. A plan keeps chip-making in C but moves packaging to V.

| Per chip | Today: package in C | Plan's claim | Likely result |
| --- | --- | --- | --- |
| Price paid | $10.00 | $10.40 | $10.40 |
| Freight | $0.20 | $0.30 | $0.30 |
| Extra duty | $2.50 | $0.00 | $2.60 |
| **Landed cost** | **$12.70** | **$10.70** | **$13.30** |

1. **Find where the key part was made.** The circuits are built in C.
2. **Ask what V does.** It packages and tests, which [Inference] is unlikely to create a new article here.
3. **Keep the duty.** 25% of $10.40 is $2.60.
4. **Compare with today.** The plan claims a $2.00 saving but likely loses $0.60 per chip.

At 500,000 chips a year, a promised $1,000,000 gain becomes a $300,000 loss, before the one-time cost of setting up the new packager.

> [!question] Faded example: your turn  
> Now the circuits are built in W and packaged in C. The price paid is $8. A manager adds the 25% C duty "because it ships from C." Complete the steps: (1) key part made in ___; (2) does C's work likely transform it? ___; (3) extra duty = ___.

> [!check]- Answer & Why  
> (1) **W.** (2) **Unlikely.** (3) **$0**, not $2.00.
>
> The same logic works in both directions. Packaging in a low-duty country may not remove a duty, and packaging in a high-duty country may not add one.

#### 3. Regional value content: earning a trade-agreement discount

First, one term. A **trade agreement** can give a lower duty rate to goods that meet its own origin rules. This is called a **preferential rate**.

Some of those rules ask how much of the product's value comes from inside the member countries. That share is the **regional value content (RVC)**. One common method is transaction value minus non-member materials, divided by transaction value, times 100: [lois-laws.justice.gc.ca](https://lois-laws.justice.gc.ca/eng/regulations/SOR-2020-155/page-4.html)

$$
\text{RVC}=\frac{\text{TV}-\text{VNM}}{\text{TV}}\times 100
$$

- **TV** is the transaction value, broadly the price of the good.
- **VNM** is the value of non-originating materials, meaning those that do not count as from the member countries.

There are other methods, and thresholds differ by agreement and product. Some rules also require particular processing steps.

**Worked example.** Invented Agreement G cuts duty from 8% to 0% if RVC is at least 40%. A device sells for $50. It uses a $16 screen and an $18 chip that are both non-originating.

1. **Add the outside materials.** $16 + $18 = $34.
2. **Compute.** (50 − 34) ÷ 50 = **32%**, so it fails.
3. **Find the ceiling.** Rearranged, maximum VNM = 50 × (1 − 0.40) = **$30**. At least $4 of outside content must go.
4. **Test a fix.** A qualifying member-made screen raises the price to $52. Now RVC = (52 − 18) ÷ 52 = **65.4%**.
5. **Compare landed cost, holding freight equal.** Before: $50 + 8\% = $54. After: $52 + $0 duty. The fix saves $2.

The new screen must itself count as originating under G. A member-country address on the invoice is not proof, which is why you map past tier 1.

> [!question] Faded example: your turn  
> TV is $80, non-originating materials are $50, and the threshold is 45%. Find the RVC, the maximum VNM, and how much outside content must be replaced.

> [!check]- Answer & Why  
> RVC = (80 − 50) ÷ 80 = **37.5%**, so it fails.
>
> Maximum VNM = 80 × 0.55 = **$44**, so at least **$6** must be replaced, assuming TV stays at $80. If the new part changes the price, recompute.

#### 4. The screen for an unseen plan

[Inference] Use this order to judge a plan:

```mermaid
flowchart TD
    A["1. Where is each key part made?"] --> B["2. What does each later country do?"]
    B --> C{"New article created?"}
    C -- "Clearly no" --> D["Origin likely stays with the earlier country"]
    C -- "Clearly yes" --> E["Origin likely moves"]
    C -- "Unclear" --> F["Do not bank the saving: get a customs ruling"]
    D --> G["3. Claiming an agreement rate? Test that agreement's rule separately"]
    E --> G
    F --> G
    G --> H["4. Recompute landed cost and TCO"]
```

I cannot verify how customs would rule on a product from a short plan. When unclear, calculate the total both ways, with and without the duty.

Real rates also need a fresh check, since US tariffs changed several times during 2026. [importcostcheck](https://importcostcheck.com/guides/us-tariff-updates/)

### Discriminative Contrast

**Twin 1: assembled versus transformed.** "We screw the finished parts together in V" describes assembly. "Processing in V creates an article with a new character and use" is the claim that has to be shown.

**Twin 2: general origin versus agreement qualification.** These are separate tests. A product can face one test for an agreement rate and another for a country-specific duty; one US example decided the origin of a Canadian-made pump for a special duty by substantial transformation. Passing an RVC test does not by itself remove every duty. [tariffwolf](https://tariffwolf.com/substantial-transformation-country-of-origin/)

For a real agreement such as USMCA (US, Mexico, Canada), check its current text. One tracker reported no legally effective change to its origin rules as of December 20, 2026. [icpainc](https://www.icpainc.org/usmca-joint-review-rules-of-origin/)

**Twin 3: risk transfer versus origin.** Under FCA at a port in V, risk passes when the goods are handed to the buyer's carrier there. If they are later damaged at sea, that point matters to the dispute. It does not make them V-origin.

**Three shortcuts that fail:**

| Shortcut | Why it fails | What to check |
| --- | --- | --- |
| "Lowest unit price wins." | Duty and other costs can reverse the ranking. | Total cost of ownership |
| "Two packagers remove the chokepoint." | Both may rely on one chip plant. | Tier-2 sources |
| "Bringing assembly home removes risk." | Imported parts can still face duty and disruption. | Where each key part is made |

### Exit Check (Retrieval & Discrimination)

> [!question] 1. The diverted shipment  
> Goods made in C are bought FCA at a port in C. Because a sea route closes, they transfer ships in V and arrive late. A colleague says, "Use V's duty rate, and since the risk was the seller's until V, the seller pays for sea damage." Correct both claims.

> [!check]- Answer & Why  
> **Origin stays C**, because changing ships does not transform goods.
>
> **Risk passed in C** when the goods were handed to the buyer's carrier, not in V. The buyer generally bears later transit risk and should look to cargo insurance or a claim against the carrier. Rerouting changes neither the named Incoterms point nor the origin.

> [!question] 2. The kit plan  
> A company will make all major bicycle parts in C and bolt them together in V. Its plan assumes V origin. What is your verdict, and what would you ask for?

> [!check]- Answer & Why  
> **Do not accept the V-origin assumption.** Simple bolting is unlikely to create a new article.
>
> Ask what parts are made where, exactly what V's process does, and for a customs ruling if the savings matter. Price the plan with the C duty included.

> [!question] 3. The agreement claim  
> Assembly moves to member country M. TV is $100, non-originating parts are $70, and the required RVC is 40%. Does it qualify? What is the most outside content allowed at this price?

> [!check]- Answer & Why  
> RVC = (100 − 70) ÷ 100 = **30%**, so it **does not qualify**.
>
> Maximum VNM = 100 × 0.60 = **$60**. Assembling in M is not enough, so at least $10 of outside content must be replaced, or the claim dropped.

> [!question] 4. The unseen plan  
> A firm now buys modules from one assembler in C. It proposes two assemblers, one in V and one at home. Both will use a chip from the same plant in C, and both only do simple assembly. The plan claims: "No C-related duty, and supply risk is halved." Evaluate it.

> [!check]- Answer & Why  
> **Duty claim: not supported.** The V module is likely to keep C origin if the C chip gives it its essential identity and assembly adds no transformation. The home-assembled module is not imported as a finished good, but the imported chip can still face the C duty on its own value.
>
> **Risk claim: not supported.** Two assemblers may protect against one assembly site stopping. The chip still has one source (supply share 100%, HHI 10,000), so a stoppage at that plant hits both.
>
> **Decision:** recompute total cost with the likely duties and setup costs. Then compare the cost of a second chip source or buffer stock with the loss it would avoid.

### Retention Anchors

- **Shipped from is not made in.**
- **Assembled in is not necessarily originating in.**
- **Substantial transformation:** new name, character or use, judged on the facts.
- **RVC:** (value − outside materials) ÷ value, for rules that use this method.
- **Two questions:** general origin and agreement qualification are tested separately.
- **Incoterms moves cost and risk, not birthplace.**
- **Unclear origin:** price it both ways before counting any saving.
