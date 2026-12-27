---
deck: Learning::reasoning_02_risk_uncertainty_decision_analysis
tags: [weave, ch05]
status: draft
---

Q: [Ch05 / Crowd vs Lifetime] What separates an ensemble average from a time average?
A: An ensemble average is taken across many players at the same point. A time average follows one player across many rounds.
Extra: Ask which one matches the decision-maker's situation: a crowd or a single path.

---

Q: [Ch05 / Ergodicity] Why must you name the quantity before calling a process ergodic?
A: The crowd and time averages can match for one quantity and differ for another in the same process.
Extra: In a repeated multiplicative coin game, average log growth matches across the two views, but mean wealth does not describe one path.

---

Q: [Ch05 / Additive vs Multiplicative] A repeated game has the same dollar stakes every round and no forced exit. How does one player's long-run dollar change per round compare with the expected value?
A: They match.
Extra: Past results do not resize later stakes. A bankroll limit that forces exit breaks this condition.

---

Q: [Ch05 / Crowd Mean] After two fair-coin rounds of +50% or −40%, starting at $100, the mean wealth is $110.25. How many of the four equally likely paths end below $100?
A: Three of the four.
Extra: The single $225 ending pulls the mean up while the other paths end at $90, $90 and $36.

---

Q: [Ch05 / Growth Factor] A fair coin multiplies your whole wealth by 1.5 or 0.6 each round. What is the long-run per-round growth factor on the typical path?
A: $\sqrt{1.5 \times 0.6} \approx 0.949$, a shrinking path.
Extra: The average factor is 1.05, but repeated results compound by multiplication.

---

Q: [Ch05 / Loss Recovery] Why does a 40% loss need more than a 40% gain to recover?
A: The gain applies to a smaller base, so it must be about 66.7%.
Extra: Recovery requires $0.6 \times g = 1$, so $g = 1/0.6$.

---

Q: [Ch05 / Volatility Drag] Two equally likely growth factors keep the same average but move farther apart. What happens to the per-round growth factor?
A: It falls.
Extra: For this two-outcome case it is $\sqrt{m^2 - s^2}$, where $m$ is the average and $s$ is the swing each side.

---

Q: [Ch05 / Unequal Odds] A typical four-round cycle has three factors of 1.2 and one of 0.6. How do you find the per-round growth factor?
A: Take $(1.2^3 \times 0.6)^{1/4} \approx 1.009$.
Extra: Cycle counts carry the probabilities; the equal-odds square-root shortcut does not apply.

---

Q: [Ch05 / Order of Returns] Why does a win followed by a loss end at the same wealth as the reverse when each result multiplies the whole amount?
A: Multiplication gives the same product in either order.
Extra: Only the counts of each factor matter, provided nothing is added or withdrawn between rounds.

---

Q: [Ch05 / Withdrawals] You withdraw a fixed amount after every round of a multiplicative investment. Does the order of good and bad returns still matter?
A: Yes. Order changes the ending wealth.
Extra: A fixed withdrawal takes a larger share after an early loss, leaving less to recover with.

---

Q: [Ch05 / Typical Path] A repeated bet has a per-round factor below 1. Does that mean every player will lose in the long run of play?
A: No. The typical path shrinks, but some players can still finish far ahead.
Extra: The factor describes what usually happens along a path, not a guarantee for each player.

---

Q: [Ch05 / Ruin] What makes ruin an absorbing state, unlike an ordinary loss?
A: Once entered, it cannot be left, so no later gain is available.
Extra: A setback you can still recover from is not absorbing, even if it is large.

---

Q: [Ch05 / Repeated Exposure] An annual ruin risk stays at 1% given survival so far. What is the approximate chance of ruin within 50 years?
A: About 40%.
Extra: $1 - 0.99^{50} \approx 0.395$; you must survive every year.

---

Q: [Ch05 / Changing Risk] Ruin risk is 10% in year one and, if you survive, 20% in year two. What is the two-year ruin risk?
A: 28%.
Extra: Multiply conditional survival: $1 - (0.9 \times 0.8)$.

---

Q: [Ch05 / Risk Memo] A memo says a fatal risk is "only p per year." What exposure fact do you need before judging it?
A: How many years the exposure will continue.
Extra: If exposure stops, accumulation stops; if it continues, survival factors keep multiplying.

---

Q: [Ch05 / Stake Size] What does a positive expected value leave unanswered about a repeated bet?
A: How much of your wealth to stake.
Extra: Expected value shows an edge; the per-round growth factor shows what a chosen stake does along one path.

---

Q: [Ch05 / All-In] You stake everything each round on a bet that triples money 90% of the time and loses it all 10% of the time. What is the chance you survive 10 independent rounds?
A: $0.9^{10} \approx 35\%$.
Extra: The mean factor is 2.7 per round, yet one total loss ends the path.

---

Q: [Ch05 / Fraction Sweep] A fair coin returns +50% or −40% on the amount staked. What happens to the typical path if you stake half your wealth every round?
A: It neither grows nor shrinks; the per-round factor is 1.
Extra: $\sqrt{1.25 \times 0.8} = 1$, while a 25% stake gives about 1.006.

---

Q: [Ch05 / Overbetting] What happens to growth and swings when you raise a repeated stake beyond the growth-maximizing fraction $f^*$?
A: Growth slows and swings get bigger.
Extra: The added stake is no longer buying extra long-run growth.

---

Q: [Ch05 / Twice Kelly] Can you assume that staking $2f^*$ is exactly the zero-growth point for every bet?
A: No. The exact point depends on the bet's payoffs and probabilities.
Extra: In an even-money bet with a 60% win rate, $f^* = 20\%$, yet a 40% stake already gives slightly negative growth.

---

Q: [Ch05 / Uncertain Edge] Why should a guessed win probability make you cautious about staking the calculated $f^*$?
A: If the guess is too high, the calculated stake can overshoot the true $f^*$.
Extra: A smaller fraction gives up some growth in exchange for protection against estimation error.

---

Q: [Ch05 / Confidence] A team says it is "very confident" and wants a large repeated stake. What evidence should you request first?
A: Its past hit rate on calls made at that same confidence level.
Extra: Stated confidence is not a win probability until it has been checked against outcomes.

---

Q: [Ch05 / Pooling] Two people each face an independent 10% chance of a $10,000 loss. Each can survive paying $5,000 but not $10,000. If they split all losses, what is each person's ruin chance?
A: 1%, down from 10%.
Extra: Ruin now needs both losses; expected loss stays $1,000 each.

---

Q: [Ch05 / Affordable Shares] Two people each face an independent 10% ruinous loss and agree to split losses. What if even a half share would ruin each of them?
A: Pooling raises each person's ruin chance from 10% to 19%.
Extra: Either member's loss now ruins both: $1 - 0.9^2$.

---

Q: [Ch05 / Common Cause] Why can a common cause defeat a risk pool with many members?
A: It makes losses cluster, leaving fewer unaffected members to pay.
Extra: A large member count does not supply independence.

---

Q: [Ch05 / Pooling vs Diversification] How does diversification differ from loss pooling?
A: Diversification splits one stake across bets; pooling combines losses and divides them among participants by a rule.
Extra: Both lose much of their protection when a shared cause makes bad outcomes arrive together.

---

Q: [Ch05 / Quiet Record] A risk pool has had a long loss-free record. Why is that not proof it is safe?
A: The record may not include the event that would break the pool.
Extra: Test what could hit many members together and whether the pool could survive it.
