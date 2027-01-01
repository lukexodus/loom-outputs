---
deck: Learning::energy_systems_power_grids_utility_economics
tags: [weave, ch06]
status: draft
---

> [Inference] This whole deck is synthesized from your chapter anchors. The scenarios and numbers are invented for practice, and I have not verified the content against outside sources.

Q: [Ch6 / Budget Units] A battery is quoted at a price per kWh and a gas plant at a price per kW. Why can't you rank the two prices directly?
A: One prices an amount of storage capacity (kWh); the other prices a size of power output (kW).
Extra: kWh of storage capacity is also a build measure, not a price per kWh delivered.

---

Q: [Ch6 / Fuel Cost] A plant has a heat rate of 7.5 MMBtu/MWh and buys fuel at $8/MMBtu. What is its fuel cost per MWh?
A: $60/MWh.
Extra: The MMBtu units cancel: (MMBtu/MWh) × ($/MMBtu) = $/MWh.

---

Q: [Ch6 / Fixed vs Variable] A built plant produces nothing for a whole year. Which costs disappear: fuel and variable bills, or fixed and capital commitments?
A: Fuel and variable bills.
Extra: Fixed and capital commitments follow from having the plant, not from running it.

---

Q: [Ch6 / LCOE Calculation] A plant costs $150 per kW per year, has no variable cost and runs at a 25% capacity factor (CF). What is its LCOE?
A: About $68/MWh: 150 ÷ (8.76 × 0.25).
Extra: One kW at full output all year makes 8.76 MWh, not 8,760 MWh.

---

Q: [Ch6 / LCOE and CF] At 40% CF, a plant's capital and fixed cost is $40/MWh and its variable cost is $20/MWh. What is its LCOE at 20% CF?
A: $100/MWh.
Extra: Capital and fixed cost doubles to $80 because output halves; variable cost stays $20 per MWh.

---

Q: [Ch6 / Cost Exposure] Which is more exposed to a rise in interest rates: a plant with heavy up-front capital, or a cheap-to-build plant with costly fuel?
A: The plant with heavy up-front capital.
Extra: The costly-fuel plant that runs many hours is instead strongly exposed to fuel price.

---

Q: [Ch6 / Merit Order] Plant A has the lower LCOE, but Plant B has the lower running cost. Both are available. Which is dispatched first?
A: Plant B.
Extra: Merit order sorts available plants by running cost; LCOE includes costs that dispatch does not change.

---

Q: [Ch6 / Uniform Price] Running costs are $0, $30 and $80/MWh, and demand requires part of the $80 plant. Under a uniform price with no scarcity premium or constraints, what margin per MWh does the $30 plant earn?
A: $50/MWh.
Extra: The last plant needed sets one price of $80 for all running plants.

---

Q: [Ch6 / Margin vs Recovery] A plant earns a positive margin above running cost all year. Why might the investment still lose money?
A: The yearly margin may be smaller than fixed operating plus capital costs.
Extra: A positive margin justifies running more readily than it justifies building.

---

Q: [Ch6 / Marginal Fuel Price] Gas is marginal and its price rises. Why can a solar plant's margin grow?
A: The market price rises while solar's running cost does not.
Extra: This holds in those hours while gas remains marginal.

---

Q: [Ch6 / Net Load] Demand is flat while solar fades at dusk. What happens to the energy price, assuming the supply stack is unchanged?
A: It rises or holds.
Extra: Net load rises; the price holds if the same block is still the last one needed.

---

Q: [Ch6 / Negative Prices] During a surplus, what kind of last block produces a price below zero?
A: One with a negative offer: it will pay to keep producing.
Extra: [Unverified] Restart costs or output-linked payments are examples of why a producer might make such an offer.

---

Q: [Ch6 / Location] Why can a full transmission line give two places different prices?
A: Different sources must serve the next MWh in each place.
Extra: Cheaper power exists on one side but no more of it can cross.

---

Q: [Ch6 / Capture Price] A solar plant sells 3 MWh at $20 and 1 MWh at $60. What is its capture price?
A: $30/MWh.
Extra: It is output-weighted (120 ÷ 4), unlike the simple average of the two prices, $40.

---

Q: [Ch6 / Self-Cannibalization] Why can adding more solar lower the price that solar itself captures?
A: The added output arrives in the same hours and pushes down prices in those hours.
Extra: LCOE can stay unchanged while market value per MWh falls.

---

Q: [Ch6 / Capacity Value] Why can the dependable contribution of added solar shrink as more solar is built?
A: The tight net-load hours move toward evening, when solar output is low.
Extra: Capacity value depends on the existing mix, not just the plant.

---

Q: [Ch6 / Storage Duration] A full battery is rated 100 MW and can deliver 200 MWh. What constant output can it sustain across a 4-hour tight window?
A: 50 MW.
Extra: Energy limits it here (200 ÷ 4); this assumes no recharging during the window.

---

Q: [Ch6 / Round-Trip Loss] A store buys at $30/MWh with 75% round-trip efficiency. What is its charging cost per MWh delivered?
A: $40/MWh.
Extra: Divide by efficiency (30 ÷ 0.75); adding 25% to the price would understate it.

---

Q: [Ch6 / Run Decision] A built store has a $40 charging cost per delivered MWh, $10 wear and $25 fixed cost per delivered MWh. The selling price is $65. Should it cycle on this spread?
A: Yes: $65 exceeds the $50 cycling floor.
Extra: This assumes no better use of the same power or stored energy.

---

Q: [Ch6 / Build Decision] A proposed store has a $40 charging cost per delivered MWh, $10 wear and $25 fixed cost per delivered MWh. It expects to sell at $65 and has no other income. Should it be built on these figures?
A: No: $65 is below the $75 building floor.
Extra: A spread can justify running an existing store without justifying a new one.

---

Q: [Ch6 / Revenue Stacking] Before adding two storage revenue streams together, what conflict must you check?
A: Whether both need the same power or stored energy at the same time.
Extra: Capacity committed to one service may be unavailable for the other.

---

Q: [Ch6 / Backup vs Balancing] A system has enough dependable MW for its peak but must cover a sudden plant failure. Is this a backup or a balancing problem?
A: Balancing.
Extra: Backup covers missing dependable MW; balancing covers surprises, swings and sudden loss.

---

Q: [Ch6 / Spill] A project's LCOE is $60/MWh before curtailment. If 20% of output is spilled and total cost is unchanged, what is the cost per delivered MWh?
A: $75/MWh.
Extra: The same cost is spread over only 80% of the output: 60 ÷ 0.8.

---

Q: [Ch6 / System Costs] Why is there no permanent per-MWh system surcharge for a technology?
A: The size and sign of each system cost depend on the existing mix and on what is being added.
Extra: System costs are not unique to wind and solar; a larger largest unit can require more reserve.

---

Q: [Ch6 / Scarcity Recovery] A peaker needs $80,000 per MW-year and costs $100/MWh to run. It earns only when the price is at a $2,100 cap. How many such hours must it run to recover that amount?
A: 40 hours.
Extra: Each MW earns a $2,000 margin per hour; a lower cap would require more hours.

---

Q: [Ch6 / Scarcity Feedback] Why can adding capacity weaken the earnings of backup plants that rely on scarcity prices?
A: It reduces the number of tight hours in which scarcity prices occur.
Extra: Better supply adequacy can reduce the income that was paying fixed costs.

---

Q: [Ch6 / Capacity Payment] A plant receives a capacity payment but is not called on all year. Is being paid consistent with that payment's purpose?
A: Yes: the payment is for being available, whether or not it runs.
Extra: Being paid does not guarantee performance; the plant still has to deliver when required.

---

Q: [Ch6 / Net Cost] Per delivered MWh, own cost is $70, wires $10, balancing $5, energy value $50 and availability value $15. What is the net cost?
A: $20/MWh.
Extra: A positive result means the priced costs exceed the priced values in this system.

---

Q: [Ch6 / Verdict Limits] A small project passes the system-value test. Why must you recalculate before approving one many times larger?
A: A large addition can change the prices and values used in the test.
Extra: A verdict holds only for the stated system, mix, scale and prices.

---

Q: [Ch6 / Unpriced Effects] A proposal's ledger has no price for its pollution effect. How should the memo handle it?
A: State it beside the ledger.
Extra: Leaving it unmentioned would silently treat it as zero.
