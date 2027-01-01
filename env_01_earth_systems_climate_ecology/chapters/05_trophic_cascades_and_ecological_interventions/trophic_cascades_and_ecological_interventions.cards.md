---
deck: Learning::env_01_earth_systems_climate_ecology
tags: [weave, ch05]
status: draft
---

Q: [Trophic Cascades / Definition] What separates a trophic cascade from a single predator–prey effect?
A: In a cascade, the predator's change is carried beyond its prey, down through further feeding links.
Extra: Predator → prey is direct; the effect on the prey's food is indirect, passed through a go-between.

---

Q: [Trophic Cascades / Otter–Kelp] Why can losing otters shrink kelp forests when otters do not eat kelp?
A: Urchins are released from predation and graze more kelp.
Extra: Otters (−) urchins (−) kelp: removing the first suppressor strengthens the second.

---

Q: [Trophic Cascades / Sign Tracing] Given otters (−) urchins (−) kelp (+) kelp fish, which way do kelp fish move when otters decline, and why?
A: Down: urchins rise, kelp falls, kelp fish fall.
Extra: Flip the direction at each (−) and keep it at each (+), provided the links hold.

---

Q: [Trophic Cascades / Sign Diagrams] What can a chain of (+) and (−) arrows predict, and what can it not?
A: It can predict the direction of change, not the size.
Extra: Magnitude depends on flow rates, and even direction fails if a link does not hold.

---

Q: [Trophic Cascades / Kelp Stock] In a stock-and-flow model of kelp, how should urchin grazing be represented?
A: As an outflow from the kelp stock.
Extra: More urchins enlarge the outflow; kelp falls only when total outflow exceeds inflow.

---

Q: [Trophic Cascades / Reversal] Why might returning otters fail to restore kelp promptly?
A: Recovery can require urchins to fall much lower than the level at which the kelp was originally lost.
Extra: The path back need not retrace the path down, and it can be slow.

---

Q: [Energy Pyramid / Efficiency] What does a transfer efficiency of $e = E_{n+1}/E_n$ measure?
A: The fraction of one trophic level's energy production that becomes production at the next level.
Extra: The rest is accounted for by uneaten tissue, waste and heat.

---

Q: [Energy Pyramid / Application] Producers make 20,000 kJ/m²/yr and each transfer is 10% efficient. What is production at trophic level 3?
A: 200 kJ/m²/yr.
Extra: Producers are level 1, so level 3 is two transfers away: $20{,}000 \times 0.1^2$.

---

Q: [Energy Pyramid / Area] A predator needs 1,000,000 kJ/yr and the level it eats produces 200 kJ/m²/yr. What is its minimum area?
A: 5,000 m².
Extra: This is a lower bound, since a predator cannot capture all of the production below it.

---

Q: [Energy Pyramid / Top Predators] Why does energy loss between levels make top predators sparse?
A: Less food energy is available per m², so each animal needs a larger area.
Extra: Food crossing the boundary, or hunting outside it, can support more animals than local production allows.

---

Q: [Energy Pyramid / Sensitivity] With two transfers, how much does level-3 energy differ between assuming $e = 0.05$ and $e = 0.20$?
A: 16-fold.
Extra: Efficiency ratios multiply ($4^2$), so treat "10%" as a first estimate and test a range.

---

Q: [Energy Pyramid / Stock vs Flow] How can a small mass of algae support a larger mass of grazers?
A: The algae are replaced quickly, so their yearly production can far exceed that of the grazers.
Extra: A biomass pyramid shows stock at one moment and can be inverted; the yearly energy flow is not.

---

Q: [Energy Pyramid / Matter vs Energy] How does the path of nutrient atoms differ from the path of energy in an ecosystem?
A: Atoms can cycle and be reused; energy passes through and leaves as heat.
Extra: This is why decomposers can recycle nutrients but cannot remove the need for new energy input.

---

Q: [Linked Populations / Turning Point] In a population model, when does a rising stock turn downward?
A: When outflow overtakes inflow; the turning point is where they are equal.
Extra: A stock can keep rising while its inflow is falling, as long as inflow still exceeds outflow.

---

Q: [Linked Populations / Update Order] Why should a simulation compute all flows before updating any stock?
A: So every flow in a time step is based on the same starting state.
Extra: Otherwise the result depends on the order of the code lines.

---

Q: [Linked Populations / Artefacts] A model shows sharp swings in grazer numbers. What test separates a numerical artefact from modelled ecology?
A: Rerun with a smaller `dt` and see whether the swings persist.
Extra: Behaviour that changes greatly with step size, or any negative stock, points to the computation.

---

Q: [Linked Populations / Time Path] Why is reporting only the new balance point of a predator removal inadequate?
A: It hides delays, overshoots and swings that occur on the way.
Extra: Links respond in sequence, so an early survey can differ from the eventual outcome.

---

Q: [Control / Direction] What distinguishes bottom-up from top-down control?
A: Bottom-up: supply from below sets a level. Top-down: eaters above set it.
Extra: Both can act on the same system.

---

Q: [Control / Keystone] What makes a species a keystone rather than simply an influential, abundant one?
A: Its influence is far greater than its share of the mass.
Extra: Abundance alone does not show how much the system depends on a species.

---

Q: [Control / Experiment Design] Which manipulation probes top-down control, and which probes bottom-up control?
A: Remove the predator or grazer for top-down; enrich the supply for bottom-up.
Extra: Each needs an untouched comparison area to show what would have changed anyway.

---

Q: [Control / Hidden Effect] After enrichment, algal stock stays flat but grazers increase. Why is "no effect on algae" premature?
A: Algae may be growing faster while grazers remove the extra.
Extra: Check growth and grazing flows; a flat stock can hide two larger, roughly balanced flows.

---

Q: [Nutrients / Decomposers] Why are decomposers essential to continued producer growth?
A: They break down dead matter and waste, releasing nutrients for reuse.
Extra: Recycled nutrients remain in the system rather than disappearing.

---

Q: [Nutrients / Limitation] Water has 50 g available N and 10 g available P, and algae use about 7 g N per 1 g P. Which limits growth?
A: Nitrogen.
Extra: Using all 10 g P would need 70 g N; fewer grams does not by itself identify the limiting nutrient.

---

Q: [Nutrients / Limitation Shift] Why does adding more of the limiting nutrient eventually stop raising the algae ceiling?
A: Something else becomes limiting.
Extra: "More nutrients" has no fixed effect without knowing which nutrient and how much.

---

Q: [Nutrients / Oxygen Loss] How can extra algal growth lead to low oxygen in cut-off bottom water?
A: Dead algae fuel decomposer respiration, which uses oxygen faster than it is replaced.
Extra: The lack of exchange is a key condition; well-mixed water can replenish oxygen.

---

Q: [Nutrients / Delayed Recovery] Why might a pond stay algae-rich after nutrient runoff stops?
A: Low bottom oxygen can let the mud release stored phosphorus, fuelling more algae.
Extra: This feedback can sustain the problem without the original external input.

---

Q: [Interventions / Second-Order Effects] What should an intervention forecast include beyond its first effect?
A: What follows from that change, including how the system reacts back.
Extra: Feedbacks can amplify, offset or delay the intended result.

---

Q: [Interventions / Removal Risk] An introduced predator is removed to protect native birds. Why could the birds still fare badly?
A: Another animal the predator had suppressed, such as an introduced nest raider, may increase.
Extra: A species being introduced does not mean its removal has no cascade.

---

Q: [Interventions / Feedback] How can a willow–beaver–water table loop sustain decline as well as recovery?
A: Fewer willows support fewer beavers, so the water table drops and willows struggle further.
Extra: The same reinforcing loop amplifies change in either direction.

---

Q: [Interventions / Limiting Conditions] Why might willows stay short after a predator reduces browsing?
A: Water or another required supply may still limit their growth.
Extra: Reducing an outflow does not guarantee enough inflow.

---

Q: [Interventions / Causal Evidence] What makes an observation useful evidence that a proposed cause drove a recovery?
A: It would be different if that cause were not acting.
Extra: Recovery that happens after an intervention could also have happened without it.

---

Q: [Interventions / Experiment Scope] Fenced willows grow taller than unfenced ones. What does this show, and what does it leave open?
A: It shows that excluding browsers raises willow growth there; it leaves open whether a returned predator reduced browsing.
Extra: An experiment answers only the question its change tests.

---

Q: [Interventions / Competing Explanations] A predator returns, vegetation recovers, and the same years are wetter. How should "the predator alone restored it" be judged?
A: Overstated; ask for comparisons that separate the effects of reduced browsing and extra water.
Extra: Competing causes can act together, so support for one does not rule out the other.

---

Q: [Interventions / Verdicts] "This reintroduction restored the ecosystem" comes with no earlier data and no comparison site. What is the verdict?
A: Unverifiable; request before-and-after data and a suitable comparison.
Extra: Unverifiable means the evidence cannot settle the claim, not that the claim is false.

---

Q: [Interventions / Effect Size] Why is a dispute over the size of a cascade not evidence that there is no cascade?
A: Researchers can disagree on how large an effect is while the effect is still real.
Extra: Judge whether the effect exists and how big it is as separate claims.
