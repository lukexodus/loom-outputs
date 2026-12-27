## Float, Peg, or Union: The Impossible Trinity

### Advance Organizer

In **ch06.it02** you saw that a central bank can defend a fixed exchange rate by selling foreign reserves or raising interest rates, and that both have limits. In **ch06.it03** you saw that money moves toward the higher expected return, which links interest rates across countries.

This unit joins those two ideas into one rule. It answers a practical question: **when a shock hits, what can this central bank still do?**

Three terms to learn before we start:

- **Capital flows:** money crossing borders to lend, deposit, or buy assets such as bonds and shares.
- **Independent monetary policy:** the central bank can set its policy interest rate to suit conditions *at home*.
- **Exchange-rate regime:** the standing rule a country follows for the price of its currency in other currencies.

---

> [!question] Entry Prediction  
> Hong Kong fixes its dollar to the US dollar, and money moves in and out freely. In 2022 Hong Kong's economy was shrinking and inflation was low, about 2%. The US central bank was raising interest rates sharply to fight its own inflation.
>
> What happened to Hong Kong's interest rates: **down** to help the economy, **unchanged**, or **up** with the US? Commit to an answer and one reason.

> [!check]- Answer & Why  
> **Up.** The Hong Kong Monetary Authority's (HKMA) rate for lending to banks went from 0.50% to 4.75% during 2022.
>
> Home conditions called for lower rates. But Hong Kong had promised a fixed exchange rate and allowed free movement of money, so its interest rate had to stay near the US rate. The worked example below shows the chain.

---

### Intuition to Formalism

#### Concrete: Britain, 1992

In 1992 Britain was in the European Exchange Rate Mechanism, an arrangement that held the pound within a narrow range against other European currencies. In practice, Germany's currency, the mark, was the anchor. Money could move freely.

- **Germany** had high inflation pressure and kept interest rates high.
- **Britain** was weak after a recession and wanted lower rates.

If British rates fell well below German rates, money would leave pounds for marks, and the pound would drop out of its range. Traders came to doubt that Britain would keep rates painfully high, and sold pounds heavily.

On 16 September 1992 the Bank of England spent reserves buying pounds, raised its rate from 10% to 12%, and announced a further rise to 15%. That evening Britain left the arrangement. The 15% never took effect. The pound fell, and by early 1993 the policy rate was 6%.

Britain wanted three things and could keep only two. It gave up the fixed rate and got back control of its interest rate.

#### Representational: the triangle

In the picture below, each **corner** is something a country would like to have. Each **side** joins two corners: a regime on that side keeps those two and gives up the **opposite** corner.

<!-- tapestry-visual:start id=ch06.it05.v1 -->
![Triangle with corners Fixed exchange rate, Free capital movement, and Independent monetary policy. The side labeled Peg or union joins the fixed rate and free capital movement. The side labeled Float joins free capital movement and independent monetary policy. The side labeled Capital controls joins the fixed rate and independent monetary policy.](Attachments/ch06_it05_v1.jpg)
*Pick a side: you keep its two corners and give up the opposite one.*
<!-- tapestry-visual:end id=ch06.it05.v1 -->

| Side | Keeps | Gives up | Episode |
| --- | --- | --- | --- |
| **Peg or union** | Fixed rate + free capital | Own interest rate | Hong Kong 2022 |
| **Float** | Free capital + own rate | Fixed rate | Britain after September 1992 |
| **Capital controls** | Fixed rate + own rate | Free capital | China, 1997–2005 |

**Capital controls** are legal limits or taxes on moving money across borders. Examples include caps on how much residents may send abroad, or approval requirements for foreigners buying local assets.

#### Abstract: the invariant rule

The **impossible trinity** says that a country cannot fully have all three of these at once: a fixed exchange rate, free capital movement, and independent monetary policy.

The reason comes from interest parity:

$$
i_{\text{home}} \approx i_{\text{foreign}} + \text{expected depreciation of the home currency}
$$

If capital is free **and** people believe the peg, expected depreciation is about zero. Therefore:

$$
i_{\text{home}} \approx i_{\text{foreign}}
$$

The foreign country whose currency you peg to now effectively sets your interest rate.

---

### First-Principles Mechanism & Misconceptions

#### Worked example: Hong Kong, 2022

The HKMA holds the exchange rate between **7.75 and 7.85 Hong Kong dollars (HK$) per US dollar (US$)**. A *higher* number means a *weaker* HK$. The interest rates and loan below are simplified to show the logic.

**Step 1: A gap opens.** Suppose US rates are 4% and Hong Kong market rates are still 1%.  
*Why it matters:* two currencies with a nearly fixed price now pay very different returns.

**Step 2: Carry trade.** A trader borrows HK$7.8 million at 1\%, converts it at 7.80 into US$1 million, and earns 4% for a year.

- Interest earned: US$40,000
- Interest owed: HK$78,000, which is US$10,000
- Gain if the exchange rate is unchanged: **US$30,000**

*Why it matters:* the peg makes the gain look nearly safe, so many people do this.

**Step 3: The HK$ weakens to the edge.** All those traders are selling HK$. The price reaches 7.85.  
*Why it matters:* the promise now requires the HKMA to act.

**Step 4: The HKMA buys HK$ with US$.** Its foreign reserves fall. Banks pay for this exchange with their balances at the HKMA, so **central-bank reserves in the banking system shrink**. These balances fell by more than half over 2022.  
*Why it matters:* defending the currency automatically drains the money banks use to pay each other.

**Step 5: Interest rates rise.** With reserves scarcer, banks pay more to borrow them overnight. The gap with US rates narrows, and the carry trade loses its appeal.

```mermaid
flowchart TD
  A["US policy rate rises"] --> B["US returns exceed Hong Kong returns"]
  B --> C["Traders sell HK dollars for US dollars"]
  C --> D["HK dollar reaches weak edge of band"]
  D --> E["HKMA buys HK dollars with US reserves"]
  E --> F["Bank reserves in Hong Kong shrink"]
  F --> G["Hong Kong overnight rate rises toward US rate"]
  G --> H["Borrowing costs rise in a weak economy"]
  G -.->|"gap closes, pressure eases"| C
```

**Spiral link (ch04.it02):** there, the central bank steered the overnight rate using its deposit floor, lending ceiling, and open market operations. Under a peg with free capital, those tools still exist, but they must be set to protect the exchange rate. The currency market, through Step 4, moves the quantity of reserves.

#### Faded example: pressure in the other direction

Denmark holds its krone close to a fixed rate against the euro, with free capital movement. In early 2015, money poured **into** kroner.

- **Step 1 (given):** High demand for kroner pushes the krone to *strengthen*.
- **Step 2 (given):** The central bank must supply more kroner.

> [!question] Complete Steps 3–5  
> 3. What does the central bank buy, and what happens to its foreign reserves?  
> 4. What happens to reserves held by Danish banks?  
> 5. Which way must the policy rate go?

> [!check]- Answer & Why  
> 3. It **buys foreign currency** with newly created kroner, so foreign reserves **rise**.  
> 4. Banks' central-bank reserves **rise**, because that is how the new kroner are paid.  
> 5. **Down**, to make holding kroner less attractive. Denmark cut one key rate to **−0.75%**, meaning banks paid to park money there.
>
> **Why this side is easier:** a central bank can create its own currency to sell, but it cannot create foreign currency. The price is the same, though: the peg decides the interest rate, whether or not that rate suits the economy.

#### Two misconceptions: Predict, Refute, Repair

> [!question] Predict: Claim 1  
> "A central bank with large reserves can fix its currency, allow free capital movement, *and* keep its interest rate well below the anchor country's rate." True or false? Why?

> [!check]- Answer & Why  
> **False as a lasting policy.**
>
> **Refute:** the lower rate gives people a reason to sell the home currency for as long as the gap lasts. Each defense uses reserves and drains bank reserves, which pushes the rate back up. If the central bank puts those bank reserves back with open market operations, the gap stays open and foreign reserves keep leaving.
>
> **Repair:** large reserves buy **time**. They do not remove the constraint. Eventually the country must let the rate rise, change the exchange rate, or restrict capital.

> [!question] Predict: Claim 2  
> "A country with a floating currency is shielded from foreign shocks." In 2022 the US raised rates while Japan kept its rates very low and let the yen move. What do you expect happened in Japan?

> [!check]- Answer & Why  
> **Refute:** the yen fell from about 115 per US dollar early in 2022 to about 150 in October. An import priced at US$100 went from ¥11,500 to ¥15,000, about **30% more** if the dollar price was unchanged. Inflation rose to about 4% by December, partly through costlier imports, with energy prices also playing a part. Japan also spent reserves to slow the fall.
>
> **Repair:** floating lets a country **choose** its response. It does not stop the shock from arriving. Here it arrived through the exchange rate and import prices. A recession abroad would also still cut demand for the country's exports.

#### Where the triangle needs care

- **The corners come in degrees.** A country can allow some exchange-rate movement, restrict some flows, and keep some control of its rate.
- **A doubted peg costs extra.** If people see a 1-in-10 chance of a 20% fall within a year, expected depreciation is about 2%. The home rate then needs to be about 2 percentage points *above* the foreign rate.
- **Parity is approximate.** Investors may also demand extra return for risk, and some assets are hard to move across borders.
- **Controls leak and have costs.** People find ways around them, and foreign investors may stay away.
- **A peg does not remove every tool.** The government budget can still be used to cool or support demand.
- **Debated:** the economist Hélène Rey has argued that with free capital movement, even floating countries are pulled strongly by US financial conditions. On this view, floating gives less independence than the triangle suggests.

---

### Contrasting Cases

The **exchange-rate regime spectrum** runs from no national currency to a freely moving one. The middle column assumes capital moves freely.

| Regime | Room for own interest rate | Meaning |
| --- | --- | --- |
| **Currency union** | None | Members share one currency and one central bank |
| **Hard peg** | Almost none | A fixed rate with a very strong commitment |
| **Adjustable peg or band** | Small | A target that can move, or a range |
| **Managed float** | Considerable | The market sets the price, with some intervention |
| **Free float** | Most | The market sets the price |

Now compare episodes:

| Case | What happened | What it shows |
| --- | --- | --- |
| **Hong Kong 2022** | Rates rose with US rates despite a weak economy | Peg + free capital: no own rate |
| **Spain, mid-2000s** | One euro-area rate was low for a booming economy | Union: no national rate at all |
| **China 1997–2005** | About 8.28 yuan per US dollar, with capital controls | Controls create room for both a peg and an own rate |
| **Malaysia 1998** | During a regional crisis: restricted money leaving, pegged at 3.80, then cut rates | Switching sides by giving up free capital. How much it helped is debated |
| **Non-example: Canada 2022** | Raised its rate from 0.25% to 4.25% as US rates also rose | Similar movement, but **chosen**. Its currency floated |

The euro area shows that you must ask **"fixed against whom?"** Spain has a fixed relationship with France because they share a currency. The euro itself floats against the US dollar, so the European Central Bank can set its own rate.

> [!question] Quick discrimination  
> Hong Kong and Canada both raised rates sharply in 2022. What single test tells you whether a country was *forced* to follow?

> [!check]- Answer & Why  
> Ask: **if it had not followed, what was it committed to do?**
>
> Canada could have kept rates lower and accepted a weaker currency. Hong Kong had promised to stop its currency passing 7.85, and that defense would have drained bank reserves and raised rates anyway. Two similar rate paths can come from different constraints.

---

### Exit Check (Unassisted Production)

Answer each from memory before opening it.

> [!question] 1. Mechanism recall  
> A pegged country with free capital sets its rate **below** the anchor country's rate. Trace the chain that follows.

> [!check]- Answer & Why  
> Money seeks the higher foreign return → people sell home currency → it weakens toward its limit → the central bank buys it with foreign reserves → foreign reserves fall and bank reserves shrink → the home overnight rate rises.
>
> **Why:** the lower rate and the fixed price together create a gain from moving money out. The pressure lasts until the gap closes or one of the three corners is given up.

> [!question] 2. Discrimination  
> Which corner does each country give up?
>
> - **A:** shares a currency with its neighbours; money moves freely.
> - **B:** sets rates for home inflation; money moves freely.
> - **C:** holds a fixed rate and sets rates for home needs.

> [!check]- Answer & Why
>
> - **A: independent monetary policy.** The shared central bank sets one rate for all members.
> - **B: a fixed exchange rate.** Its rate can differ from foreign rates because the currency is free to adjust.
> - **C: free capital movement.** Limits on flows stop money from moving enough to break the peg or force the rate.

> [!question] 3. Novel transfer  
> Veltria (invented) pegs its crown to the US dollar, with free capital movement. A drought pushes Veltria's inflation to 9%. At the same time, the US is **cutting** rates.
>
> Veltria's central bank wants to raise its rate. What happens if it does so and keeps everything else? What are its options, and what does each cost?

> [!check]- Answer & Why  
> **If it just raises the rate:** money flows in → the crown faces pressure to strengthen → the central bank creates crowns to buy dollars → bank reserves rise → the overnight rate is pushed back down. Draining those reserves again attracts still more inflows.
>
| Option | What it gains | What it costs |
| --- | --- | --- |
| Keep peg and free flows | Stable exchange rate | Accepts a rate unsuited to home inflation |
| Keep peg, tighten the budget | Cools demand without breaking the trinity | Lower spending or higher taxes; weaker output |
| Let the crown strengthen or float | Own rate; cheaper imports | Loses the fixed rate; exporters are squeezed |
| Restrict inflows | Peg plus some rate control | Less foreign investment; leaks |
>
> **Why caution on rates:** the drought is a supply shock. Higher rates cannot grow food, and they reduce output. The case for tightening is stronger if second-round effects or rising inflation expectations appear.
>
> **Balance-of-payments angle:** the pressure here is from inflows, so reserves *rise*. Running out is not the problem; losing control of bank reserves and inflation is.

> [!question] 4. Spiral link (ch04.it02)  
> Under a float, a central bank chooses an overnight rate and uses its floor, ceiling, and open market operations to hit it. What changes under a believed peg with free capital?

> [!check]- Answer & Why  
> The **tools** are similar, but the **target** is no longer a free choice. The rate must sit near the anchor country's rate. Currency intervention also adds or removes bank reserves. If open market operations reverse this so as to hold a different rate, the currency pressure continues and may grow.

---

### Retention Anchors

**Lean primitives**

- **Three corners:** fixed exchange rate, free capital movement, independent monetary policy.
- **Three sides:** peg or union, float, capital controls.
- **First question for any case:** fixed against whom, and can money move?

**Causal edges**

- Believed peg + free capital → home rate ≈ anchor rate.
- Home rate too low → money leaves → reserves spent → bank reserves shrink → rate rises.
- Home rate too high → money enters → currency bought with new home money → bank reserves rise → rate falls.
- Float + foreign rate rise → currency tends to weaken → imports cost more.

**Refuted misconceptions**

- ✗ "Enough reserves let a country have all three." → Reserves buy time.
- ✗ "Floating blocks foreign shocks." → It changes the route and widens the choice of response.

**Next:** Thailand 1997, a closer look at what happens when a peg breaks.
