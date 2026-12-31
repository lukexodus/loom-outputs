---
deck: Learning::fin_03_credit_markets_interest_rates_risk
tags: [weave, ch08]
status: draft
---

Q: [Ch8 / Counterparty Chains / Transfer] A lender is owed 50 by a failed firm, holds 20 of collateral against it, and expects to recover 40% of the unprotected part. What is its loss?
A: 18, from (50 − 20) × (1 − 0.40).
Extra: Recovery applies here to the claim left after collateral, not to the full 50.

---

Q: [Ch8 / Counterparty Chains / Transfer] A firm has equity of 10 and takes two separate default losses of 6 each. Does it survive?
A: No. The total loss of 12 exceeds its equity.
Extra: Each hit looks survivable alone, but both draw on the same equity buffer.

---

Q: [Ch8 / Counterparty Chains / Causal] Why can a firm survive the first round of a default cascade and still fail later?
A: A later failure can add an indirect loss to the hit it has already taken.
Extra: Retest every exposed firm whenever a new firm fails, counting each claim only once.

---

Q: [Ch8 / Counterparty Chains / Boundary] A failed firm has lent money to Borrower B. Does the firm's failure by itself give B a default loss?
A: No. B still owes the money.
Extra: A default loss moves from borrower to lender, although B could be hurt separately if it relied on new funding from that firm.

---

Q: [Ch8 / Counterparty Chains / Causal] Why must the counterparty cascade end when there are finitely many firms?
A: Each continuing round needs at least one new failure, and the supply of surviving firms is finite.
Extra: In this model the cascade stops at the first round with no new failure.

---

Q: [Ch8 / Counterparty Chains / Contrast] How can spreading claims across more partners help with a small shock but hurt with a large one?
A: Small losses may be diluted enough to absorb, while large ones may still breach buffers at many connected firms.
Extra: Test both shock sizes, because more links also mean more routes for loss.

---

Q: [Ch8 / Shared Assets / Contrast] What separates price-mediated contagion from counterparty contagion?
A: Price-mediated contagion passes through the value of a shared asset, while counterparty contagion passes through a claim one firm has on another.
Extra: Two firms can infect each other through a market price without ever trading with each other.

---

Q: [Ch8 / Shared Assets / Contrast] What turns common asset exposure into a crowded trade?
A: The holders are too numerous or large for the buyers available when they try to exit.
Extra: Owning the same asset creates the link; limited exit capacity makes it especially dangerous.

---

Q: [Ch8 / Shared Assets / Transfer] A firm has assets of 1,000, all in one bond, and equity of 50. Another holder's fire sale cuts the price 3%. What share of equity is lost?
A: 60%, since the loss is 30 against equity of 50.
Extra: At 20× leverage, each 1% fall in assets removes 20% of the original equity.

---

Q: [Ch8 / Shared Assets / Causal] Why can one forced sale cause another institution to make a forced sale?
A: The first sale lowers the price, and the other holder's equity loss breaches a binding limit.
Extra: Without a binding constraint or cash need, the second holder may take a loss without selling.

---

Q: [Ch8 / Funding Contagion / Transfer] Bank B has no claim on failed Bank A and holds none of its assets, but lenders stop renewing B's funding because its business model looks like A's. Which channel is this?
A: Information contagion through guilt by similarity, producing a funding freeze.
Extra: Suspicion can cut off cash before any direct loss is shown.

---

Q: [Ch8 / Funding Contagion / Causal] How can a funding freeze turn an illiquid firm into an insolvent one?
A: It forces asset sales at depressed prices, and the booked losses consume equity.
Extra: Weaker solvency can then cause more funding to leave, closing the loop.

---

Q: [Ch8 / Funding Contagion / Contrast] In a panic, what mainly shapes the run pressure on a firm, and what mainly shapes its ability to survive it? [Inference]
A: Resemblance and runnability shape the pressure; cash and loss-absorbing equity shape survival.
Extra: [Inference] A firm can attract suspicion and still survive if its buffers are large enough.

---

Q: [Ch8 / Collateral Channel / Causal] Why can a protection seller face a cash crisis even though no default has occurred on the protected asset?
A: A markdown can trigger a collateral call under the contract.
Extra: This needs an interim collateral clause; the cash demand can arrive long before any default.

---

Q: [Ch8 / Collateral Channel / Transfer] A protection seller is downgraded while the protected asset's price stays unchanged. How can its collateral call still grow?
A: The downgrade can tighten the contract's collateral terms.
Extra: The call depends on the contract and the seller's condition, not only on asset value.

---

Q: [Ch8 / Collateral Channel / Causal] Why is concentrated protection selling more dangerous than modest, varied protection selling?
A: One shock can trigger many large cash demands on the same seller at once.
Extra: A seller with ample cash and modest, varied exposures may pay and stop the chain.

---

Q: [Ch8 / Collateral Channel / Contrast] What makes wrong-way risk worse than ordinary counterparty risk?
A: The amount owed to you rises as the payer's ability to pay weakens.
Extra: The hedge is most fragile in the states where you need it most.

---

Q: [Ch8 / Collateral Channel / Transfer] Your protection is now worth 50, you hold 30 of the seller's collateral, and the seller fails. How much is still unprotected before any recovery?
A: 20.
Extra: Collateral protects only up to the amount received; later increases in the claim can remain unsecured.

---

Q: [Ch8 / Collateral Channel / Boundary] A protection contract has no interim collateral clause. What risk builds for the buyer as the protected asset is marked down?
A: A growing unsecured claim on the seller.
Extra: Removing calls delays the seller's cash demand but does not ensure it can pay later.

---

Q: [Ch8 / Contagion Map / Transfer] A firm holds bonds worth 200 with duration 5, and its equity is 15. Yields rise 2 percentage points. What does the duration estimate say about solvency?
A: It is insolvent: the estimated loss is 20, which exceeds equity of 15.
Extra: The estimate is 200 × 5 × 0.02 and ignores convexity, hedges and other balance-sheet changes.

---

Q: [Ch8 / Contagion Map / Contrast] A firm has positive equity, but debt due this week exceeds its cash plus what it can raise from asset sales. Is it failing a solvency test or a liquidity test?
A: The liquidity test.
Extra: Positive equity does not produce cash on the due date, and a fire sale may then erase solvency too.

---

Q: [Ch8 / Contagion Map / Transfer] A firm with equity of 8 must sell assets carried at 50 for 20% below that value. Is "only a liquidity problem" still a sound diagnosis?
A: No. The sale loses 10, more than its equity, so it becomes insolvent.
Extra: Always reprice forced sales and then recompute equity.

---

Q: [Ch8 / Contagion Map / Contrast] Two banks lose money when rates rise, each on bonds it simply continues to hold. Is this contagion on those facts?
A: No. It is a shared shock with no shown transmission from one bank to the other.
Extra: A forced sale by either bank could create a price channel; an unmentioned link remains unknown.

---

Q: [Ch8 / Contagion Map / Transfer] A lender of last resort gives a solvent but illiquid firm enough cash to meet withdrawals. Which causal arrow does this mainly cut?
A: Funding loss → forced asset sales.
Extra: Cash lent against debt does not reverse losses already booked or add equity.

---

Q: [Ch8 / Hedge Diagnosis / Contrast] Why can a portfolio with tiny net DV01 still suffer a large loss?
A: Credit spreads or different maturity buckets can move in ways the net figure does not capture.
Extra: A hedge offsets only the exposure that moves with it.

---

Q: [Ch8 / Hedge Diagnosis / Causal] Why can an economically sound hedge still cause a firm to fail?
A: Its losses can demand cash before the offsetting gain is received as cash.
Extra: A match in value is not necessarily a match in cash timing.

---

Q: [Ch8 / Hedge Diagnosis / Boundary] Why does a AAA rating not settle whether an asset can cause severe losses?
A: A rating does not guarantee its price or rule out rare, severe outcomes.
Extra: Find the loss threshold and test many defaults arriving together.

---

Q: [Ch8 / Stress Testing / Causal] Why run a reverse stress test when the likely scenario looks safe?
A: To find what conditions would break the firm.
Extra: A benign likely case says little about the distance to failure on other paths.

---

Q: [Ch8 / Stress Testing / Transfer] A portfolio fails after a gradual 4-point rate rise or a sudden 2-point rise that triggers margin calls. Which breaking point is nearer, and what must the verdict state with it?
A: The 2-point rise, stated as depending on a sudden rate path.
Extra: Breaking points can differ by path because cash demands depend on timing.

---

Q: [Ch8 / Unaided Diagnosis / Boundary] When should missing data lower your confidence in a verdict?
A: When the missing value could change the verdict.
Extra: A gap that cannot flip the conclusion is not decision-relevant.

---

Q: [Ch8 / Unaided Diagnosis / Boundary] A case brief mentions no exposure between two firms. What can you conclude about a link between them?
A: It is unknown, not proven absent.
Extra: State the assumption and how discovering a link would affect the verdict.

---

Q: [Ch8 / Unaided Diagnosis / Causal] Why should a verdict name the evidence that would make you change your mind?
A: It exposes what the conclusion depends on and makes it testable.
Extra: Flip evidence works alongside the claim, assumptions and confidence level.
