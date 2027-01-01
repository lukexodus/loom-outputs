---
deck: Learning::semiconductors_cyberphysical_automation
tags: [weave, ch01]
status: draft
---

Q: [Ch1 / Die size and defects] On the same production line, why does a larger die design usually lose a greater *share* of its dies?
A: Each die covers more area, so it has a higher chance of catching at least one killer defect.
Extra: The line's defect density can stay the same while its yield changes with die size.

---

Q: [Ch1 / Die geometry] A square die's side length doubles. By what factor does its exposure to killer defects grow?
A: Four, because the average number of defects per die scales with area, not side length.
Extra: This is the expected defect count. The probability of failure does not simply quadruple.

---

Q: [Ch1 / Edge loss] Why does dividing wafer area by die area overestimate the number of dies printed?
A: Square or rectangular dies cannot fully fill the round edge, and partial dies there are unusable.
Extra: This edge loss is separate from defect loss, so a gross die is not yet a working chip.

---

Q: [Ch1 / Area term vs ring term] Why does doubling die area leave you with *fewer than half* as many gross dies?
A: The area term halves, but the subtracted edge (ring) term shrinks only by a factor of $\sqrt{2}$.
Extra: In $\text{dies} \approx \pi r^2/A - 2\pi r/\sqrt{2A}$, the edge penalty becomes relatively heavier as $A$ grows.

---

Q: [Ch1 / Gross-die calculation] Using $\pi r^2/A - 2\pi r/\sqrt{2A}$, about how many gross 100 mm² dies fit on a 300 mm wafer?
A: About 640.
Extra: Use $r = 150$ mm: the area term is about 707 and the edge term about 67.

---

Q: [Ch1 / Chiplets] A wafer run gives 600 good chiplets, and each product needs two of them. What is the most products it can supply?
A: 300.
Extra: Count cost and output per complete product, not per chiplet. Any later losses would lower the number further.

---

Q: [Ch1 / Meaning of the exponent] In $Y = e^{-AD}$, what physical quantity is $A \times D$?
A: The average number of killer defects per die.
Extra: $A$ and $D$ need matching area units, and 100 mm² equals 1 cm².

---

Q: [Ch1 / Why exponential] Why does the simple yield model curve exponentially instead of falling in a straight line with area?
A: A die works only if every tiny patch of it is clean, so the patches' survival chances multiply.
Extra: This relies on defects landing independently with the same density everywhere.

---

Q: [Ch1 / Yield calculation] A 150 mm² die is made at $D = 0.2$ killer defects per cm². What yield does the simple model predict?
A: $e^{-0.3}$, or about 74%.
Extra: Convert first: 150 mm² is 1.5 cm². The result is an average over many dies, not a promise for one wafer.

---

Q: [Ch1 / Area scaling] A die yields 81%. What should a die of half that area yield on the same process?
A: About 90%, which is $0.81^{1/2}$.
Extra: Multiplying area by $k$ raises the old yield to the power $k$, assuming random, independent defects at the same $D$.

---

Q: [Ch1 / Cost denominator] "Wafer price ÷ printed dies" is offered as the cost per chip. Why is this too low?
A: Unsellable dies still consume wafer money, so the price must be divided by sellable dies only.
Extra: This gives die cost from the wafer, not the full cost of a finished chip.

---

Q: [Ch1 / Sellable die cost] A wafer costs $10,000 and prints 500 dies, of which 60% are sellable. What is the cost per sellable die?
A: About $33.
Extra: The 300 sellable dies share the whole wafer price (illustrative figures).

---

Q: [Ch1 / Flawless vs sellable] How can a die with a killer-grade defect still be sold?
A: The defect lands where a spare can replace the block, or where the block can be switched off and the die sold as a lesser version.
Extra: Without such design provisions, one killer defect normally scraps the die, and its location decides whether they help.

---

Q: [Ch1 / When spares backfire] A spare adds 5% to die area on a design that already yields 97%. Why does it raise cost per sellable die?
A: Even rescuing every bad die gains at most about 3%, which is less than the output lost by printing fewer dies.
Extra: Redundancy pays only when rescued dies outweigh the dies given up to the extra area.

---

Q: [Ch1 / Redundancy ceiling] Spares protect most of a die. What still caps its sellable yield?
A: The chance that the unprotected region has no killer defect.
Extra: A defect in unprotected logic cannot be repaired by spares located elsewhere.

---

Q: [Ch1 / Binning income] Why is it wrong to multiply every binned sellable die by the full product's price?
A: Cut-down versions are different products with their own prices and buyers.
Extra: Binning can raise the number of sellable dies without making each one equally valuable.

---

Q: [Ch1 / One-time design cost] Why can a design change that lowers cost per die still lose money on a small production run?
A: Its one-time design cost is spread over too few units for the per-unit saving to repay it.
Extra: The break-even volume is the one-time cost divided by the saving per unit.

---

Q: [Ch1 / Yield learning] Why does cost per good die usually fall as a process ramps?
A: Engineers find and remove failure causes, so more dies per wafer work and share the wafer price.
Extra: A yield figure is true only as of its date, and a launch value is not permanent.

---

Q: [Ch1 / Time to volume] On the same new process, why does a large die usually reach affordable volume production later than a small one?
A: Its early yield is lower, so defect density must fall further before its cost becomes acceptable.
Extra: This assumes the same cost target logic and no large difference in spares or binning.

---

Q: [Ch1 / Clustered defects] For the same average defect density, why does clustering usually give better yield than $e^{-AD}$ predicts?
A: Several defects pile onto the same die, leaving more dies untouched.
Extra: A die already dead loses nothing more from an extra hit, so the random-independence assumption no longer holds.

---

Q: [Ch1 / Random vs design-related] Cleaning the fab has cut random defects, but yield is stuck below target on one layout shape. What kind of problem is this?
A: A design-related failure, which sets a yield ceiling until the design or the process handling of that shape is changed.
Extra: $e^{-AD}$ for random particles does not capture this systematic loss.

---

Q: [Ch1 / Comparing yield claims] Supplier A reports 90% yield and Supplier B reports 70%. Why can't you yet conclude that A has the cleaner process?
A: The die sizes may differ, and a smaller die yields higher even at the same defect density.
Extra: The dates and the definitions of "good" must also match before the comparison is fair.

---

Q: [Ch1 / Definition of "good"] A reported yield jumps after partly disabled dies start counting as "good". What has *not* necessarily improved?
A: The share of flawless dies.
Extra: A looser metric can raise the percentage with no change in defect density.

---

Q: [Ch1 / Missing assumptions] A yield claim omits die size. How can you still analyse it responsibly?
A: State a few plausible die sizes, recompute for each, and report the resulting range as conditional.
Extra: An assumed value must stay visibly labelled as an assumption, not turn into a fact.

---

Q: [Ch1 / Cost vs profit] You have computed a chip's cost per good die. Why can't you yet state the profit per chip?
A: Profit needs the selling price and all other costs, while this figure covers only wafer cost shared among good dies.
Extra: One-time design cost and the steps after wafer fabrication sit outside this number.
