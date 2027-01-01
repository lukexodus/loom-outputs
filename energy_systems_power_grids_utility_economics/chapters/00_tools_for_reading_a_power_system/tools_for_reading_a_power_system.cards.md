---
deck: Learning::energy_systems_power_grids_utility_economics
tags: [weave, ch00]
status: draft
---

Q: [Ch00 / Reading Quantities] Why can multiplying by a conversion factor change a figure's unit without changing the quantity?
A: The factor is a fraction equal to 1, because its top and bottom describe the same amount.
Extra: Put the unwanted unit on the opposite side of the fraction so that it cancels.

---

Q: [Ch00 / Unit Conversion] Convert 4,500 kWh to MWh, and say why the number gets smaller.
A: 4.5 MWh. Each MWh holds 1,000 kWh, so fewer of the larger unit are needed.
Extra: 4,500 kWh × (1 MWh / 1,000 kWh) = 4.5 MWh.

---

Q: [Ch00 / Prefix Boundary] A document rates a power plant at "500 mW". Why is the capital letter worth querying?
A: m means one thousandth and M means one million, so mW and MW differ by a factor of 1,000,000,000.
Extra: A plant context suggests a typo for MW, but confirm it against the source.

---

Q: [Ch00 / Conversion Limits] One figure is monthly use in kWh and another is yearly use in MWh. Why does converting MWh to kWh not make them comparable?
A: The conversion matches the units but leaves the periods different.
Extra: Put both on the same time basis as a separate step.

---

Q: [Ch00 / Power vs Energy] What different questions do kW and kWh answer?
A: kW says how fast energy is transferred. kWh says how much energy was transferred.
Extra: Energy equals power × time when the power is steady.

---

Q: [Ch00 / Power vs Energy] An ideal battery holds 10 kWh. What happens to its running time if the load rises from 2 kW to 4 kW?
A: It halves, from 5 hours to 2.5 hours.
Extra: With stored energy fixed, a faster draw empties it sooner; real losses are ignored here.

---

Q: [Ch00 / Power Limit] A battery stores 100 kWh but can output at most 5 kW. Why can't it run an 8 kW load by itself?
A: The load needs a higher rate than the battery can supply.
Extra: More stored energy extends duration but does not by itself raise the power limit.

---

Q: [Ch00 / Ratings] A plant rated 500 MW averages 300 MW over 10 hours. How much energy does it produce?
A: 3,000 MWh.
Extra: Delivered energy depends on actual power and running time, not on the rating alone.

---

Q: [Ch00 / Loss Chains] Why do a 10% loss followed by a 5% loss of the remainder not make a 15% loss?
A: The 5% applies to a smaller base. Survival is 0.90 × 0.95 = 0.855, so the loss is 14.5%.
Extra: Along a chain, multiply survival fractions.

---

Q: [Ch00 / Working Backwards] A route loses 20% of what enters it. How much must enter to deliver 80 MWh?
A: 100 MWh, found as 80 / 0.80.
Extra: Adding 20% to 80 gives only 96, because the loss is measured on the input.

---

Q: [Ch00 / Weighted Average] Of the energy entering two routes, 75% takes one with 4% loss and 25% takes one with 12% loss. What is the overall loss?
A: 6%.
Extra: 0.75 × 4% + 0.25 × 12% = 6%, closer to the route with the larger share.

---

Q: [Ch00 / Cost at Plant vs Customer] Energy costs USD 45 per MWh entering a network with 10% losses. What is the energy cost per delivered MWh?
A: USD 50.
Extra: 45 / 0.90 = 50, before any charge for the network itself.

---

Q: [Ch00 / Returns and Spending] Why might a firm earning an allowed percentage return on investment not be rewarded for spending less?
A: The return in money is calculated on the amount invested, so a smaller investment earns a smaller return.
Extra: Whether extra spending actually benefits the firm also depends on what that money costs it.

---

Q: [Ch00 / Load Graphs] Demand is 100 MW for 6 hours, then 300 MW for 2 hours. Why is the average not 200 MW?
A: The levels last different times. The average is 1,200 MWh / 8 h = 150 MW.
Extra: Weight each height by its width.

---

Q: [Ch00 / Peak vs Average] "Our average demand is below our capability." Why does this not show that demand can always be met?
A: The peak can exceed capability even when the average does not.
Extra: Equipment has to cope with the demand at each moment.

---

Q: [Ch00 / Timing] A solar owner says, "We produce as much energy each year as you use." What must you still ask?
A: Whether it is produced **when** it is used.
Extra: Equal yearly MWh can hide hourly shortages and surpluses.

---

Q: [Ch00 / Served Demand] Why can a record showing demand never exceeded supply still hide a shortage?
A: Customers who were cut off may be missing from the measured demand.
Extra: Served demand and wanted demand differ during load shedding.

---

Q: [Ch00 / Storage Ratings] An ideal battery is rated 100 MW and 400 MWh. How long can it discharge at full power from full?
A: 4 hours.
Extra: MW limits the rate, MWh sets the amount, and both are needed to find duration.

---

Q: [Ch00 / Stocks and Flows] A reservoir's inflow stops growing but stays above its outflow. What does the water level do?
A: It keeps rising.
Extra: A stock's direction depends on inflow compared with outflow, not on whether inflow is growing.

---

Q: [Ch00 / Feedback] What separates a balancing loop from a reinforcing loop?
A: A balancing loop opposes a disturbance, while a reinforcing loop amplifies it.
Extra: "Reinforcing" describes the direction of the effect, not whether the outcome is good.

---

Q: [Ch00 / Delay] Why can a strong, delayed correction make a system overshoot?
A: Action continues before the effect of earlier action is visible, so too much correction accumulates.
Extra: Count what is still on the way before correcting again.

---

Q: [Ch00 / Cascades] Why can one failed part lead to further failures in a network?
A: Its duty shifts to others, and any without enough spare capacity can overload and shift still more.
Extra: Enough spare capacity in the right places can contain the failure.

---

Q: [Ch00 / Redundancy] Two lines each rated 100 MW carry 70 MW apiece. In a simple case where one fails and all its flow moves to the other, why is this not full backup?
A: The survivor would need to carry 140 MW, above its 100 MW rating.
Extra: Backup also fails if one event can remove both lines.

---

Q: [Ch00 / Network Survival] The sources have enough supply and a path to the customer still exists. Why might supply still be interrupted?
A: The links on that path may be unable to carry the required flow.
Extra: Being connected is not the same as having enough capacity.

---

Q: [Ch00 / Coordination] How can power plants respond to a falling frequency without a controller instructing each one?
A: They sense the shared signal and apply their own local rules to add power.
Extra: This balancing response can stop the fall, but some other jobs still need central command.

---

Q: [Ch00 / Marginal vs Average Cost] Total cost is 5,000 for 100 units and 5,020 for 101 units. What is the marginal cost of unit 101?
A: 20.
Extra: The new average is about 49.70, which is not what the extra unit added.

---

Q: [Ch00 / Relevant Costs] Why can't a cost that is the same under every option tip a decision?
A: It cancels when the options are compared.
Extra: "Fixed" depends on the decision and time span at hand.

---

Q: [Ch00 / Opportunity Cost] Why can using stored water today be costly even if releasing it needs no cash payment?
A: It gives up the best later use of that water.
Extra: The more valuable the later use, the higher the opportunity cost now.

---

Q: [Ch00 / Incentives] A backup service helps the whole grid, but its owner is not paid for providing it and faces no requirement to. Why might it go unprovided?
A: The owner bears the cost while others receive the benefit.
Extra: Ask who decides and what changes for them if they take the step.

---

Q: [Ch00 / Time Value] You know an amount due $n$ years from now. Why do you divide by $(1+r)^n$ to value it today?
A: It is the smaller present sum that would grow into that amount at rate $r$.
Extra: Going forward in time multiplies by the same factor.

---

Q: [Ch00 / Level Payments] Why is each level annual payment larger than $P/n$ when $r > 0$?
A: It must repay the principal and also the interest on the balance still owed.
Extra: For 1,000 at 10% over 2 years, each payment is about 576.19, not 500.

---

Q: [Ch00 / Amortisation] Why does the interest part of a level payment shrink over time?
A: Interest is charged on the remaining balance, which falls as principal is repaid.
Extra: With the total payment fixed, more of each later payment goes to principal.

---

Q: [Ch00 / Capital Charge] Why is a plant's yearly capital recovery amount not its whole yearly cost of supplying power?
A: It covers recovering the investment with its return, not fuel or other operating costs.
Extra: Add the other relevant costs before judging the cost of supply.

---

Q: [Ch00 / Program State] You change an input in a program, but the stored result stays the same. What ordering error should you check?
A: Whether the calculation ran again **after** the input changed.
Extra: A variable keeps its last assigned value and does not update like a spreadsheet formula.

---

Q: [Ch00 / Missing Input] A program has a plant's MW and a price per MWh. What is still needed to estimate revenue from energy?
A: The running hours, along with the power level during them.
Extra: MW × hours gives the MWh that the price applies to.

---

Q: [Ch00 / Loop Totals] What goes wrong if a running total is reset to 0 inside the loop?
A: Earlier values are discarded, leaving only the last pass's contribution.
Extra: Initialise before the loop, accumulate inside, and report after.

---

Q: [Ch00 / Time Step] Half-hour power readings are 100, 200 and 300 MW. How much energy do they represent, taking each as steady for its interval?
A: 300 MWh.
Extra: (100 + 200 + 300) × 0.5 h = 300; omitting the time step doubles the answer.

---

Q: [Ch00 / Conditions] Hourly readings are 100, 200 and 300 MW. How much energy lies above a 150 MW limit?
A: 200 MWh.
Extra: Count only the excess in each hour: 0 + 50 + 150.
