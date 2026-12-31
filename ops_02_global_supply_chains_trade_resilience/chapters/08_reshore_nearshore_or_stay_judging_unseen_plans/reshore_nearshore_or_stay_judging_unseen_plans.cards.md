---
deck: Learning::ops_02_global_supply_chains_trade_resilience
tags: [weave, ch08]
status: draft
---

Q: [Ch08 / TCO comparison basis] A plan sets a domestic factory-gate price against an offshore delivered cost. Why can't you rank the two yet?

A: They end at different delivery points, so the domestic figure may omit costs the offshore figure includes.

Extra: Put both on the same unit, delivery point, volume and horizon before subtracting.

---

Q: [Ch08 / Break-even tariff] Only the offshore option pays duty. Its TCO before duty is USD 50, home TCO is USD 56 and offshore customs value is USD 40. What is $t^*$?

A: $(56 - 50) \div 40 = 15\%$.

Extra: The denominator is customs value because duty is charged on that base, not on TCO.

---

Q: [Ch08 / Imported parts] Home TCO before duty is USD 56 and includes parts with USD 15 customs value. Offshore TCO before duty is USD 50 on USD 40 customs value. One tariff rate hits both. What is $t^*$?

A: $(56 - 50) \div (40 - 15) = 24\%$.

Extra: Duty on imported parts offsets some of the tariff's advantage to home production.

---

Q: [Ch08 / Ramp-up cost] A one-time USD 600,000 ramp-up serves a three-year plan at 100,000 units a year. How much belongs in home TCO per unit (undiscounted)?

A: USD 2, spread over all 300,000 units in the horizon.

Extra: Dividing by one year's volume gives USD 6 and overstates the home option's break-even tariff.

---

Q: [Ch08 / Volume sensitivity] Why can higher volume lower the home option's $t^*$?

A: Its fixed costs are shared across more units, narrowing the per-unit cost gap.

Extra: This depends on the cost structure and capacity, so recompute at low, expected and high volume.

---

Q: [Ch08 / DDP and duty] An offshore quote is DDP and already includes import duty. What goes wrong if you add the tariff to it?

A: Duty is counted twice, making the offshore option look too expensive.

Extra: To test a different rate, first separate the duty already built into the price.

---

Q: [Ch08 / Origin] A supplier moves only final assembly to a nearby country. Why is duty-free treatment still unproven?

A: Assembly or shipment there does not by itself make the product originate there.

Extra: Apply the actual rule for that product and market, and price both outcomes while it is unclear.

---

Q: [Ch08 / General origin vs agreement qualification] A product's general origin is a partner country. Why might it still pay the non-preferential duty rate?

A: It may fail the trade agreement's own qualification rule, which is tested separately.

Extra: A country-of-origin answer alone does not secure a preference.

---

Q: [Ch08 / RVC] A product is valued at USD 100 with USD 45 of non-originating materials. Does it pass a hypothetical 60% threshold under $(V - M) \div V$?

A: No. Its RVC is 55%.

Extra: Use this formula only where the applicable rule calls for it, since valuation methods differ.

---

Q: [Ch08 / Domestic concentration] A plan replaces three independent foreign sites with one domestic plant. Which new exposure should the risk ledger show?

A: Concentration: one local event can now remove the whole supply.

Extra: A shorter distance does not create independent sources.

---

Q: [Ch08 / Inherited dependency] Final assembly moves home but still uses the same overseas chip fabricator. Is chip-fabricator risk removed, retained or added?

A: Retained.

Extra: Moving one stage leaves its upstream links in place unless they also change.

---

Q: [Ch08 / Shared sub-tier] When does adding a second supplier fail to protect against an outage?

A: When both suppliers depend on the same source or route that is knocked out.

Extra: Dual sourcing helps with independent failures, not a shared cause.

---

Q: [Ch08 / Lead time and buffers] How can a shorter delivery time leave a reshored operation more exposed?

A: It can tempt the firm to cut stock that was still covering retained upstream risks.

Extra: Less stock means a shorter time-to-survive.

---

Q: [Ch08 / Recovery gap] A reshored line can survive 5 weeks without an input, but the source needs 9 weeks to recover. With no other response, what happens?

A: The input is unavailable for 4 weeks, so dependent output stops.

Extra: Compare time-to-survive with time-to-recover even when the source is nearby.

---

Q: [Ch08 / Ramp-up fragility] Why can a new plant cause a shortage even when no disaster occurs?

A: Immature skills, yields or suppliers can keep usable output below demand.

Extra: Keep a real fallback until the new line has proved its output and quality.

---

Q: [Ch08 / Phasing] What separates a protective phased reshoring plan from one that only delays the same bet?

A: Measurable gates for moving forward, backed by a fallback that actually exists.

Extra: A smaller first stage commits less money but may cost more per unit.

---

Q: [Ch08 / Expected loss vs survival] A plan has the lower expected loss, but its single bad event would exhaust the firm's cash. Why isn't the lower average enough?

A: An average does not show whether the firm survives that event.

Extra: Test the severe case separately from the expected-value comparison.

---

Q: [Ch08 / Incoterms] Under CIF Rotterdam, the seller pays freight to Rotterdam. Why can the buyer still bear a loss at sea?

A: Risk passes when the goods are on board at the port of shipment.

Extra: Paying for carriage and bearing transit risk can fall on different parties.

---

Q: [Ch08 / Decision deadline] You have 12 days of cover and an air-freight response takes 5 days. What is the latest day to launch it?

A: Day 7, from $C - L = 12 - 5$.

Extra: A negative result means that response can no longer prevent a gap on its own.

---

Q: [Ch08 / Missing inputs] A reshoring memo has no estimate for tooling cost and leaves the line out. What hidden assumption has it made?

A: That tooling costs zero.

Extra: Show the line as unknown, with a date to resolve it and a default action.

---

Q: [Ch08 / Flip conditions] A memo says home wins above a 15% tariff. Volume then changes. Can you still use 15%?

A: No. Recompute the break-even tariff with the new volume.

Extra: A flip condition holds only while the other inputs stay fixed.
