---
deck: Learning::energy_systems_power_grids_utility_economics
tags: [weave, ch05]
status: draft
---

Q: [Sun and Wind / Variability vs uncertainty] Solar output falls sharply every evening at a time known well in advance. Is that fall itself evidence of variability or of uncertainty?
A: Variability: the output changes. Uncertainty is how far the actual value may differ from the forecast.
Extra: A large change can be predictable because the sun's position is calculable, while weather is harder to foresee.

---

Q: [Sun and Wind / Forecast error] Wind was forecast at 800 MW but produces 650 MW. Using actual = forecast + error, what is the error?
A: −150 MW.
Extra: A negative error is a shortfall that reserves or another late action must cover.

---

Q: [Sun and Wind / Geographic smoothing] Why can wind farms at well-separated sites give a steadier total than one site?
A: Their weather differs, so highs at some sites offset lows at others.
Extra: A weather system wider than the spacing can drop the sites together and leave little smoothing.

---

Q: [Sun and Wind / Assured output] A planner says spreading wind farms widely guarantees a minimum output. What record would you use to test this?
A: Combined output of all the sites in the same hours, especially the lowest hours.
Extra: Spreading helps, but it does not by itself set an assured floor.

---

Q: [Duck Curve / Net load] In one hour, demand is 30 GW, 20 GW of solar runs at a 0.7 output fraction, and wind gives 2 GW. What is net load?
A: 14 GW.
Extra: Subtract capacity × that hour's fraction (14 GW solar), not nameplate capacity.

---

Q: [Duck Curve / Evening peak] Why can much more solar cut midday net load yet leave the evening peak unchanged?
A: If the net peak falls after dark, solar's output fraction then is zero, so added capacity contributes nothing.
Extra: Midday energy helps that peak only if something such as storage moves it there.

---

Q: [Duck Curve / Ramp] Net load rises from 12 GW at 4 p.m. to 27 GW at 7 p.m. What is the average ramp?
A: 5 GW per hour.
Extra: Check the steepest single hour too, since it can exceed the average and plants must keep up with it.

---

Q: [Duck Curve / Net-load floor] Midday net load is 6 GW, but plants that must stay on cannot go below 9 GW in total. What problem does this create?
A: A 3 GW surplus that must find room or be curtailed.
Extra: Annual solar energy alone would not reveal this hourly conflict.

---

Q: [Curtailment / Congestion vs oversupply] A wind farm is turned down because its outgoing line is full, while gas plants serve demand beyond that line. Which type of curtailment is this?
A: Congestion curtailment.
Extra: The system has room for the energy, but the path to that room is too small.

---

Q: [Curtailment / Transmission limits] Why can't a bigger internal line, by itself, fix system-wide oversupply?
A: A line moves power to existing room, but oversupply means the whole system lacks room.
Extra: A link to a neighbouring system with spare room is different because it adds room.

---

Q: [Curtailment / Binding limits] A line upgrade removes a bottleneck, yet some curtailment remains. How is that possible?
A: Another limit now binds, such as a second constrained path or system-wide oversupply.
Extra: Relieving one constraint guarantees only that this constraint is looser.

---

Q: [Curtailment / Economics] Why can eliminating the last bit of curtailment be a poor investment?
A: The extra rescue equipment is often used less, so its value can fall below its cost.
Extra: Zero fuel cost does not make capturing or moving the energy free.

---

Q: [Storage / Conversion losses] A store is 90% efficient charging and 90% efficient discharging. With no waiting loss, how much returns from 100 MWh of input?
A: 81 MWh.
Extra: Sequential efficiencies multiply (0.9 × 0.9).

---

Q: [Storage / Standing loss] A store holds 100 MWh and loses 2% of its remaining contents each day. How much is left after three days?
A: About 94.1 MWh.
Extra: Multiply by (1 − 0.02) once per day; any discharge conversion loss comes afterwards.

---

Q: [Power vs energy / Load size] Stores A and B each hold 400 MWh, rated 100 MW and 200 MW. Which can carry a 150 MW load by itself?
A: Only B.
Extra: MW limits the size of the load; MWh limits how long it can be carried.

---

Q: [Power vs energy / Partial load] About how long can a 100 MW, 400 MWh store supply a steady 50 MW load?
A: About 8 hours.
Extra: This assumes 400 MWh is deliverable; the quoted 4-hour duration applies at full output.

---

Q: [Power vs energy / Backup time] Why does raising a store's MW rating, with the same MWh, not extend backup for an unchanged load?
A: Run time at that load depends on the deliverable MWh, which did not change.
Extra: At full output, the higher rating actually gives a shorter duration.

---

Q: [State of charge / Charging limit] A 50 MW store has 20 MWh of room, 80% charging efficiency and a 100 MW surplus available for one hour. How much should it draw?
A: 25 MWh.
Extra: Take the smallest of surplus energy (100), power limit × time (50) and room ÷ efficiency (25).

---

Q: [State of charge / Time step] A store discharges at 40 MW for one 15-minute step. How much energy does it deliver?
A: 10 MWh.
Extra: MWh = MW × step length in hours.

---

Q: [State of charge / Energy balance] A store starts with 10 MWh, takes 100 MWh at 80% charging efficiency and delivers 70 MWh, with no other losses. What is its final charge?
A: 20 MWh.
Extra: Taken × efficiency = given + (final charge − starting charge).

---

Q: [State of charge / Starting charge] Why can a full starting charge make a "no unmet demand" result misleading?
A: The model gets stored energy that it never had to obtain during the simulated period.
Extra: Compare starting and ending charge to see whether the run depended on draining the store.

---

Q: [State of charge / Foresight] Why might a store perform worse in operation than in a model that knows all future shortages?
A: Real operators may spend or withhold charge wrongly because they act on uncertain forecasts.
Extra: Perfect foresight lets a model save energy for exactly the hours that need it.

---

Q: [Seconds to seasons / Cycles] Capital cost is USD 300,000 per MWh of capacity and the annual charge factor is 0.10. What is capital cost per delivered MWh at 10 cycles a year?
A: USD 3,000.
Extra: c = K × a ÷ N; at 300 cycles it would be USD 100, before charging energy, losses and operating costs.

---

Q: [Seconds to seasons / Cost and use] Why does one storage machine not have a single cost per delivered MWh?
A: Its use pattern changes how many MWh share the capital payment.
Extra: Rarely used backup therefore needs very cheap energy capacity.

---

Q: [Seconds to seasons / Multi-day shortfall] A 2 GW shortfall lasts continuously for five days. How much energy must be supplied?
A: 240 GWh.
Extra: A 2 GW, 4-hour store delivers only 8 GWh, so matching the MW is not enough.

---

Q: [Storage claims / Homes powered] A 100 MW, 400 MWh battery serves 80,000 homes averaging 1.2 kW each. About how long can it do so from full?
A: About 4.2 hours.
Extra: 1.2 kW is a US yearly average; use local peak-hour demand and deliverable MWh when known.

---

Q: [Storage claims / Double use] Why can't the same stored MWh be promised to both the evening peak and a later outage without recharging?
A: Energy delivered for the first job is no longer available for the second.
Extra: A backup claim depends on the charge remaining when the outage starts.

---

Q: [Storage claims / Scope of a verdict] A test shows that a battery can cover an evening gap. Why does this not show it can cover a calm, cloudy week?
A: The week requires far more accumulated energy, and recharging opportunities may be scarce.
Extra: "Helps for hours" also leaves cost unsettled.
