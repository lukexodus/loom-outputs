---
deck: Learning::materials_manufacturing_industrial_safety
tags: [weave, ch04]
status: draft
---

Q: [Ch4 / Three Routes] Why does casting require a mold, when machining starts straight from a solid?
A: Liquid has no shape of its own, so something must hold it in the target shape while it solidifies.
Extra: The mold is paid for before the first good part, and reusing it is what rewards quantity.

---

Q: [Ch4 / Three Routes] In what each one spends per part, how does machining differ from additive manufacturing?
A: Machining spends cutting time removing material as chips. Additive spends machine time building the part up in layers.
Extra: Neither is automatically cheaper, because geometry, material and quantity all matter.

---

Q: [Ch4 / Process Choice] An engineer says, "This shape is complex, so print it, whatever the order size." What is wrong?
A: Shape and material narrow the feasible options, but quantity still helps decide among them.
Extra: A route with expensive tooling can lose at 20 parts and win at 20,000.

---

Q: [Ch4 / Unit Cost] A supplier says, "It costs $9 per part." What must you ask before using that figure?
A: "At what quantity?"
Extra: With a fixed cost, unit cost is $U = F/n + v$, so it changes with $n$.

---

Q: [Ch4 / Unit Cost] How do you test whether a line on a bill is a fixed or a variable cost?
A: Ask, "Do I pay this again for one more part?" If no, it is fixed for that run. If yes, it is variable.
Extra: Setup is fixed within a batch but is paid again for each new batch.

---

Q: [Ch4 / Unit Cost] A job totals $1,400 for 100 parts and $2,600 for 400 parts. What are $v$ and $F$?
A: $v = \$4$ per part and $F = \$1{,}000$.
Extra: $v = 1200/300$, then $F = 1400 - 4(100)$. This assumes the same $F$ and $v$ at both quantities.

---

Q: [Ch4 / Unit Cost] With $F = \$1{,}000$ and $v = \$4$, what happens to unit cost when quantity doubles from 100 to 200?
A: It falls from $14 to $9, not to $7.
Extra: Doubling $n$ halves only the fixed share $F/n$.

---

Q: [Ch4 / Unit Cost] A route has $F/n = \$0.10$ and $v = \$12$. Will doubling the order lower its unit cost much?
A: No. It saves only $0.05, from $12.10 to $12.05.
Extra: Unit cost is already close to $v$, so lowering $v$ is the bigger lever.

---

Q: [Ch4 / Crossover] A mold route costs $6,000 fixed plus $2 per part. Machining costs $500 fixed plus $13 per part. Where is the crossover?
A: $Q^* = 5500/11 = 500$ parts.
Extra: Divide the difference in fixed costs by the saving per part, not the whole mold cost.

---

Q: [Ch4 / Crossover] If $Q^* = 500$ exactly, what is the first whole quantity at which the tooled route is strictly cheaper?
A: 501.
Extra: At 500 the totals tie. A fractional $Q^*$ is simply rounded up.

---

Q: [Ch4 / Crossover] Route A costs $200 fixed plus $5 per part. Route B costs $900 fixed plus $7 per part. What is the crossover decision?
A: There is no crossover at any positive quantity. A always wins on cost.
Extra: B is beaten on both costs, so the formula's negative answer has no production meaning.

---

Q: [Ch4 / Tool Life] A $4,000 mold saves $2 per part over a route with no tooling, but wears out after 1,500 parts. Does buying molds ever pay off?
A: No. Each mold saves at most $3,000 against its $4,000 cost.
Extra: The calculated crossover of 2,000 parts is beyond the tool's life.

---

Q: [Ch4 / Requirements] The cheapest route at your volume produces parts that fail the strength requirement. Where does it belong in the cost comparison?
A: Nowhere. Remove it before comparing costs.
Extra: A crossover ranks costs, not whether a part is strong enough.

---

Q: [Ch4 / Molding Cycle] A mold has 4 cavities and a 30 s cycle (clamp, inject, cool, eject). What is the machine time per part?
A: 7.5 seconds.
Extra: Parts in separate cavities share one cycle, so time per part is cycle time ÷ cavities.

---

Q: [Ch4 / Printing vs Molding] Why does printed unit cost level off at a much higher value than molded unit cost in a typical small plastic part?
A: A nozzle must trace each part, while a mold already stores the shape and forms it in seconds.
Extra: The floor is $M + rt$ (material plus machine rate × time per part), and printing's $t$ stays large.

---

Q: [Ch4 / Printer Farm] One printer needs 2 hours per part. What happens to machine-hours per part if you run 10 identical printers?
A: They stay at 2. Only output per day rises, up to tenfold.
Extra: Copying a machine adds capacity but by itself does not spread the work of making each part.

---

Q: [Ch4 / Buy-to-Fly] You buy 4 kg of stock to make a 0.5 kg finished bracket. What is the buy-to-fly ratio?
A: 8:1.
Extra: The extra mass is paid for on every part, so higher volume alone does not dilute it.

---

Q: [Ch4 / Scrap Recovery] A part uses 4 kg of stock at $10/kg, and its 3.5 kg of clean scrap sells for $2/kg. What is the net material cost?
A: $33 per part.
Extra: $40 − $7. Mixed or dirty scrap may recover little or nothing.

---

Q: [Ch4 / Finishing] A mold route has a $5,500 fixed premium and saves $11 per part. Finishing then adds a $1,000 fixture and $1 per part to that route only. What is the new crossover?
A: 650 parts, up from 500.
Extra: $6500/10$: finishing raised the premium and also shrank the saving.

---

Q: [Ch4 / Change Allowance] There is a 20% chance of a design change that would cost $8,000 in tooling rework. What allowance belongs in the estimate?
A: $1,600.
Extra: This is an average. If an $8,000 hit would be unaffordable, assess that outcome separately.

---

Q: [Ch4 / Change Allowance] A mold route wins by $1,000 before design risk, and a change would cost it $8,000 (the other route nothing). At what probability of change do the routes tie?
A: 12.5%.
Extra: $1000/8000$: you only need to judge whether the real risk is above or below this tie point.

---

Q: [Ch4 / Lead Time] Tooling takes 10 weeks but parts are needed in 3. How can this change the cost comparison, even if tooling wins at full volume?
A: You may need a stopgap process for the early parts, adding its own setup and per-part costs.
Extra: Lead time first tests whether a route can deliver, then adds any cost of bridging the gap.

---

Q: [Ch4 / Hidden Costs] A quote omits finishing, scrap recovery, design changes and lead time. Can you assume that adding them will favor the low-tooling route?
A: No. Hidden costs can favor either route.
Extra: Add each cost to the route that actually incurs it, then recompute the comparison.
