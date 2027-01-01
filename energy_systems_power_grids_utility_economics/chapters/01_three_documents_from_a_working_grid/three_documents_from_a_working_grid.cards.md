---
deck: Learning::energy_systems_power_grids_utility_economics
tags: [weave, ch01]
status: draft
---

Q: [Ch01 / Shared Network] A customer says, "My electricity comes from the plant across town." What is wrong with this model?
A: Sources and users share one network, so a user's power can't be assigned to one particular plant.
Extra: A nearby plant affects local flows, but it has no private delivery path to that customer.

---

Q: [Ch01 / High Voltage] Why does long-distance transmission use high voltage?
A: For the same power, higher voltage needs less current, so the wires heat less.
Extra: Line heating scales with current squared (I²R).

---

Q: [Ch01 / High Voltage] A line delivers the same power at double the voltage, with the same resistance. What happens to its heating loss?
A: It falls to about one quarter.
Extra: Current halves, and loss scales with the square of current.

---

Q: [Ch01 / Losses] A connected grid has 100 GW of load and no storage charging. Why must generation exceed 100 GW?
A: It must also supply the energy lost along the way.
Extra: For one region alone, imports can cover part of the load and losses.

---

Q: [Ch01 / Wires and Storage] A town's load suddenly rises and it has no local storage. Can the wires cover the extra from a reserve?
A: No. Connected sources must supply more, almost at once.
Extra: Wires are a path; storage is separate equipment with its own owner and cost.

---

Q: [Ch01 / Outage Reach] Identical faults hit two neighbourhoods' feeds. Why might only one neighbourhood go dark?
A: The other has an available alternative route for its power.
Extra: The alternative only helps if it is in service and has enough spare capacity.

---

Q: [Ch01 / Trigger vs Condition] In a post-mortem, how does a trigger differ from a contributing condition?
A: The trigger sets a particular chain moving; a contributing condition was already true and made the chain likelier, bigger or harder to stop.
Extra: Name the chain first, because different chains can have different triggers.

---

Q: [Ch01 / Timeline Logic] A log shows an alarm failure before a line trip. Does that order show the alarm failure caused the trip?
A: No. Order alone does not prove cause.
Extra: A causal claim also needs a mechanism or other evidence linking the two events.

---

Q: [Ch01 / Cascade] Why can one disconnected line make further line trips more likely?
A: Its flow shifts to other lines, which then carry more.
Extra: With enough spare capacity, the other lines absorb it and the chain stops.

---

Q: [Ch01 / Cascade] Three lines share 180 MW equally and each is limited to 80 MW. One disconnects. What problem appears?
A: The other two would carry 90 MW each, 10 MW over their limit.
Extra: Equal sharing is a teaching simplification; real flows depend on the network.

---

Q: [Ch01 / Line Sag] How can a rise in current lead a line to touch a tree?
A: More current heats the wire, and the hotter wire sags lower.
Extra: Contact also depends on the clearance below, so a hotter wire does not always touch.

---

Q: [Ch01 / Lost Information] During a developing fault, why is losing the control room's monitoring dangerous even if it trips no line?
A: Operators may act late, giving the chain longer to run.
Extra: This is a contributing condition: it weakens the response.

---

Q: [Ch01 / Outage vs Shortage] A city blacks out. Can you conclude there was too little generation?
A: No. An outage does not by itself prove a shortage.
Extra: Line faults and protective disconnections can cut customers off from adequate supply.

---

Q: [Ch01 / Net Load] Demand is 20 GW, wind used is 3 GW and solar used is 9 GW. What is net load?
A: 8 GW.
Extra: Net load is demand minus the wind and solar actually used.

---

Q: [Ch01 / Curtailment] Demand is 20 GW, available wind is 3 GW and available solar is 14 GW. Other supply cannot go below 5 GW. With wind used first and no storage or exports, how much solar is curtailed?
A: 2 GW.
Extra: Only 15 GW remains for wind and solar; the 5 GW floor is an assumption of this example.

---

Q: [Ch01 / Evening Ramp] Net load rises from 8 GW to 26 GW over three hours. What is the average evening ramp?
A: 6 GW per hour.
Extra: The ramp measures how fast other supply must increase, on average.

---

Q: [Ch01 / Duck Curve] How can adding solar panels steepen the evening net-load ramp?
A: It can lower midday net load while doing little for demand after sunset.
Extra: If net load is already at its floor, extra noon output is curtailed instead of deepening the dip.

---

Q: [Ch01 / Value of Extra Solar] Solar is being curtailed at noon. Does this make added panels useless all day?
A: No. Their output remains useful in hours that still have room for it.
Extra: Curtailment is specific to particular times and places.

---

Q: [Ch01 / Local Curtailment] The whole system has no surplus, yet one solar farm is curtailed. What could explain this?
A: Crowded local lines cannot carry all of its output away.
Extra: A system-wide balance does not guarantee enough capacity on every route.

---

Q: [Ch01 / Battery Power Limit] Surplus solar is 3 GW and an empty battery can charge at no more than 2 GW. How much surplus remains at that moment?
A: 1 GW.
Extra: GW limits how fast a battery charges, however much empty GWh capacity it has.

---

Q: [Ch01 / Battery Energy Limit] A surplus of 2 GW lasts five hours. An empty 2 GW battery holds 8 GWh. Ignoring losses, why is some surplus still left over?
A: The battery is full after four hours.
Extra: GWh limits how much can be stored; the remaining 2 GWh needs another use or is curtailed.

---

Q: [Ch01 / Chart Reading] A chart's "demand" already has rooftop solar subtracted. What error should you avoid when computing net load?
A: Subtracting rooftop solar a second time.
Extra: Check what "demand" includes before doing the arithmetic.

---

Q: [Ch01 / Regulation] Why does a regulated utility need outside approval for its prices?
A: It supplies an essential service that customers cannot switch away from.
Extra: A commission's review stands in for the pressure that competing sellers would provide.

---

Q: [Ch01 / Requested Revenue] A filing requests $500 million in annual revenue. Why is it wrong to call this $500 million of profit?
A: Requested revenue is the total money asked for, which also has to cover costs.
Extra: Return to investors is only one part and may appear on more than one line.

---

Q: [Ch01 / Requested vs Approved] A utility files for a 12% increase. What can you say about next year's bills from the filing alone?
A: Only what the utility is asking for, not what will be approved.
Extra: The commission can approve, reduce or reject, and some costs can change bills between rate cases.

---

Q: [Ch01 / Fixed Charges] Why does raising the fixed charge give low-use households a larger percentage rise, all else unchanged?
A: The same added amount is measured against a smaller starting bill.
Extra: A fixed charge does not shrink when a household uses less.

---

Q: [Ch01 / Bill Impact] A utility says bills will rise "8% overall." Why can't you apply 8% to your own bill?
A: An overall figure need not match the change for your customer type and level of use.
Extra: Ask for the bill impact at a stated usage level.

---

Q: [Ch01 / Operator vs Owner] An operator orders a plant to reduce output. Does that show the operator owns the plant?
A: No. Authority to direct a plant is separate from ownership.
Extra: Different jobs may sit in different companies or in one company.

---

Q: [Ch01 / Market Structure] What distinguishes an integrated electricity arrangement from a restructured one?
A: Integrated arrangements bundle the grid's jobs; restructured ones split them among separate parties.
Extra: Many real systems mix the two.

---

Q: [Ch01 / Accountability] An operator had authority to act and enough time, but the screen showed stale line data. Which part of the accountability test failed?
A: Information.
Extra: Judging a decision requires knowing what the decision-maker could see then; who maintained the data is a further question.

---

Q: [Ch01 / Incentives] Why can a return on investment favour building over cheaper solutions?
A: More approved investment can mean more return for the utility.
Extra: This is a possible incentive, so it does not show that any particular project is wasteful.
