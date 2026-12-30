---
deck: Learning::epidemiology_clinical_evidence_health_systems
tags: [weave, ch06]
status: draft
---

Q: [Ch06 / Outbreak curves] Everyone was exposed at the same meal. Why do their symptom onsets form a spread-out hump instead of a single spike?
A: Incubation periods differ between people.
Extra: One exposure time does not mean one onset time.

---

Q: [Ch06 / Outbreak curves] Cases of an illness keep appearing at a fairly steady level for weeks. Why does this not by itself rule out a shared source?
A: A source that stays contaminated can keep exposing people and give a long, drawn-out curve.
Extra: Curve shape suggests a route of spread but does not prove it.

---

Q: [Ch06 / Source testing] A hypothetical illness incubates for 1–3 days. A banquet on June 5 is blamed, but many cases began June 12–15. Does a single exposure at the banquet explain them?
A: No. Those onsets are 7–10 days later, well outside the incubation range.
Extra: Check for a later exposure, a continuing source, or person-to-person spread.

---

Q: [Ch06 / Reporting delay] A recent onset date has 30 counted cases, and by this age about 60% of cases are usually in. What is the estimated true count?
A: About 50 (30 ÷ 0.60).
Extra: The correction is rough if the fraction is small or reporting patterns have changed.

---

Q: [Ch06 / Incidence vs prevalence] A treatment keeps people with a chronic infection alive longer without curing it. New infections are unchanged. What happens to prevalence?
A: It rises, because people remain in the "currently has it" group longer.
Extra: Rising prevalence alone does not show that spread is accelerating.

---

Q: [Ch06 / Attack rate] At an event with 200 people, 40 were already immune and 32 of the others became ill. What is the attack rate?
A: 20% (32 ÷ 160).
Extra: Dividing by all 200 gives 16% and understates the risk to people who could catch it.

---

Q: [Ch06 / Household attack rate] A household has 6 people: the first case, 1 immune contact and 4 susceptible contacts. Two susceptible contacts become ill. What is the secondary attack rate?
A: 50% (2 ÷ 4).
Extra: The first case and protected contacts are not among those at risk of secondary infection.

---

Q: [Ch06 / Attack rate vs speed] One outbreak reaches a 30% attack rate in 4 days, another in 4 months. What does the attack rate tell you about which spread faster?
A: Nothing. It gives the share who became ill, not the pace.
Extra: Judging speed requires timing information.

---

Q: [Ch06 / CFR vs IFR] A town has 10 deaths, 200 confirmed cases and an estimated 2,000 infections. Why is its CFR ten times its IFR?
A: Only 1 in 10 infections was confirmed, so the CFR denominator (200) is a tenth of the IFR denominator (2,000).
Extra: CFR is 5% and IFR is 0.5%, assuming the death count is complete.

---

Q: [Ch06 / Death lag] Why can a running-total CFR read too low while an outbreak is growing quickly?
A: Many recent cases are already in the denominator, but some of their deaths have not happened yet.
Extra: It settles as outcomes resolve, but still describes only confirmed cases.

---

Q: [Ch06 / Death lag] Cases are falling steeply. Why can this week's deaths divided by this week's cases look alarmingly high?
A: The deaths largely come from earlier, larger waves of cases, while the denominator is the newer, smaller one.
Extra: Match deaths to the cases they arose from.

---

Q: [Ch06 / IFR estimation] An antibody survey misses many past infections. In which direction does this bias the estimated IFR?
A: Upward, because the estimated number of infections is too small.
Extra: False positives push the other way and make IFR look too low.

---

Q: [Ch06 / $R_0$ vs effective $R$] What distinguishes $R_0$ from effective $R$?
A: $R_0$ applies at the start with no immunity or control; effective $R$ applies under current conditions.
Extra: Neither is a fixed property of a germ, since both depend on population and setting.

---

Q: [Ch06 / Threshold at one] A generation has 100 cases and $R$ stays at 0.8. About how many cases are expected two generations later?
A: 64 (100 → 80 → 64).
Extra: $R$ below 1 means decline, not an immediate stop.

---

Q: [Ch06 / Size of a cut] $R$ is 3, and a measure cuts transmission by 50%. Will the outbreak shrink?
A: No. The new $R$ is 1.5, so it still grows.
Extra: The test is whether the resulting $R$ is below 1, not how large the cut sounds.

---

Q: [Ch06 / Speed vs reach] Outbreak A has $R = 3$ with 12 days per generation; B has $R = 2$ with 3 days. Starting from one case each, why is B's generation larger on day 12?
A: B has completed four rounds ($2^4 = 16$), while A has completed one (3).
Extra: This idealized comparison shows why you compare equal dates, not equal numbers of rounds.

---

Q: [Ch06 / Serial interval] Why can a serial interval be negative when a generation interval cannot?
A: The infected person may show symptoms before their infector does, but cannot be infected before the transmission that infected them.
Extra: Serial interval runs symptoms to symptoms; generation interval runs infection to infection.

---

Q: [Ch06 / Estimating $R$] Two analysts fit the same growing curve, but one assumes a longer generation interval. Whose estimate of $R$ is higher?
A: The one assuming the longer interval.
Extra: Each round must multiply more to produce the same growth over more days; this direction applies to a growing outbreak.

---

Q: [Ch06 / Vaccine coverage] $R_0 = 4$ and the vaccine is 90% effective at preventing infection. What coverage reaches the herd immunity threshold under even mixing?
A: About 83% (0.75 ÷ 0.90).
Extra: This assumes no immunity from past infection.

---

Q: [Ch06 / Limits of vaccine alone] $R_0 = 5$ and vaccine effectiveness against infection is 70%. What does a required coverage of about 114% mean?
A: Vaccination alone cannot reach the threshold; another source of immunity or control is needed.
Extra: The calculation is $(1 - 1/5) ÷ 0.70$.

---

Q: [Ch06 / Control layers] $R = 2$. Two independent measures cut transmission by 30% and 40%. Are they enough to produce decline?
A: Yes. $2 × 0.70 × 0.60 = 0.84$.
Extra: Multiply what each layer lets through; adding the cuts overstates the effect.

---

Q: [Ch06 / Herd immunity boundary] Immunity is above the herd threshold. Why can a susceptible visitor still be infected?
A: The threshold means chains tend to shrink, not that all transmission has stopped.
Extra: Individual risk remains when an infectious contact occurs.

---

Q: [Ch06 / Clustering] A town's average immunity exceeds the threshold, yet an outbreak takes off in one community. What is the most important explanation to check?
A: Whether that community is under-protected and mixes mainly among itself.
Extra: A town-wide average assumes away uneven mixing.

---

Q: [Ch06 / Overdispersion] $R = 2$, but transmission is highly uneven. Why might several separate introductions all die out?
A: Most cases may infect few or none, while rare cases account for many infections.
Extra: A few fizzles do not show that the disease cannot spread.

---

Q: [Ch06 / Backward tracing] Why can finding where a case caught the infection uncover more cases than tracing only that person's contacts?
A: The case is likely to have come from someone who infected many, so the source may have other infected contacts.
Extra: Find the source, then trace forward from it; the advantage is greatest when spread is uneven.

---

Q: [Ch06 / Superspreading control] Why can limiting large gatherings reduce $R$ sharply for one disease and much less for another?
A: The effect depends on how much transmission is concentrated in those gatherings.
Extra: A superspreading event reflects circumstances as well as the case, so it is not a reason to blame one person.

---

Q: [Ch06 / Testing changes] Reported cases rise from 100 to 200 as tests rise from 1,000 to 4,000. Why can't you conclude that infections doubled?
A: Much more testing can find more of the infections that already existed.
Extra: Positivity fell from 10% to 5%, but trends need comparable people and testing rules.

---

Q: [Ch06 / Positivity vs prevalence] Why is 15% test positivity not evidence that 15% of the town is infected?
A: Tested people are not a random sample of the town.
Extra: People with symptoms or known exposure may be much more likely to be tested.

---

Q: [Ch06 / Dashboard $R$] Testing is expanding rapidly. Why might an $R$ estimated from reported case counts be too high?
A: Better detection adds to the apparent growth in cases.
Extra: Ask what data produced $R$ before treating a value above 1 as real growth.

---

Q: [Ch06 / Excess deaths] A period has 1,300 deaths from all causes when 1,000 were expected. Why can't all 300 excess deaths be assumed to be from the outbreak disease?
A: Excess mortality captures the net change across all causes.
Extra: It can include indirect effects, and its value depends on the expected baseline.

---

Q: [Ch06 / Event risk] An event is very likely to include an infectious person. Why does that not establish that a large cluster is likely?
A: Presence of an infectious person and wide spread from that person are separate probabilities.
Extra: Crowding, ventilation, duration and individual variation affect how far it spreads.
