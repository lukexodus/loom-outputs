## One harvest must last a year: grain stocks

### Advance Organizer

**Where you are.** This is the first step of Chapter 6, *Commodity Markets: Why Food Prices Jump*. A **commodity** is a bulk good, such as rice, wheat or maize, where one tonne of a given grade can stand in for another.

**What you already have:**

- **Fair comparisons:** a number means little until you know what you are comparing it with.
- **Stocks and flows:** a stock is an amount held now, a flow is an amount moving per period, and change = in − out.
- **Production = yield × area:** a harvest can grow through more land or through more from each hectare.

**The problem this solves.** A rice field may deliver its harvest in a few weeks, but people eat every week of the year. Something has to carry food across the gap. That something also decides whether a bad season is an inconvenience or a crisis.

Recall the 2008 puzzle: a record rice harvest, yet the price roughly tripled. A harvest figure alone cannot tell you how secure a food system is. This unit adds a second number to check.

---

> [!question] Entry Prediction  
> An island grows one rice crop a year and does no trade. It normally harvests **520 thousand tonnes** and uses **520 thousand tonnes** a year. Just before this year's harvest, **130 thousand tonnes** are still in storage.
>
> Drought hits while the rice is flowering, a sensitive growth stage, and the harvest is only **450**.
>
> Commit to an answer: **(a)** Must people eat less this year? **(b)** Is anything different a year from now?

> [!check]- Answer & Why  
> **(a) Not necessarily.** There are 130 + 450 = 580 thousand tonnes available, which is more than the 520 needed. Old grain covers the 70 missing from the new harvest.
>
> **(b) Yes.** Only 580 − 520 = 60 is left before the next harvest, down from 130. Meals look the same, but the protection against a second bad year has more than halved. The damage shows up in the storehouse before it shows up on plates.

---

### Concrete-to-Abstract Model

#### Concrete: count the storehouse in weeks

The island uses 520 thousand tonnes over 52 weeks, which is **10 thousand tonnes a week**. The 130 thousand tonnes in storage just before harvest would therefore feed the island for **13 weeks**.

That leftover has a name. **Carryover stock** is the grain still in storage when the new harvest arrives, carried over from earlier harvests. It is counted at this point because this is usually when the store is at its lowest.

#### Representational: one store, one flow in, one flow out

```mermaid
flowchart LR
    O["Carryover from last year"] --> S["Grain store"]
    H["New harvest: arrives in a short burst"] --> S
    S --> U["Use all year: food, feed, fuel, seed, losses"]
    S --> C["Carryover into next year"]
    C -. "becomes next year's starting stock" .-> O
```

The dotted arrow matters most. This year's ending is next year's beginning, so good and bad luck are **passed forward**.

Here is the island over three years: a normal harvest, a short one, then a good one. The store jumps at each harvest and drains steadily afterwards.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 340" width="100%" role="img" aria-label="Grain in store over three years: a jump at each harvest and a steady fall, ending at 13, 6 and 10 weeks of carryover">  
<title>Grain store over three years (svg_diagram)</title>  
<g stroke="currentColor" stroke-width="1" fill="none">  
<path d="M70,30 L70,300 L690,300" />  
<path d="M270,300 L270,306 M470,300 L470,306 M670,300 L670,306" />  
</g>  
<path d="M70,251.7 L70,58.6 L270,251.7 L270,84.6 L470,277.7 L470,69.7 L670,262.9" stroke="`#2f7fc1`" stroke-width="3" fill="none" />  
<g fill="`#2f7fc1`">  
<circle cx="70" cy="251.7" r="4" />  
<circle cx="270" cy="251.7" r="4" />  
<circle cx="470" cy="277.7" r="4" />  
<circle cx="670" cy="262.9" r="4" />  
</g>  
<g fill="currentColor" font-family="sans-serif" font-size="12" text-anchor="middle">  
<text x="108" y="272">13 wk left</text>  
<text x="265" y="273">13 wk left</text>  
<text x="465" y="295">6 wk left</text>  
<text x="645" y="284">10 wk left</text>  
<text x="170" y="322">Year 1: harvest 520</text>  
<text x="370" y="322">Year 2: harvest 450</text>  
<text x="570" y="322">Year 3: harvest 560</text>  
<text x="55" y="304">0</text>  
<text x="52" y="174">350</text>  
<text x="52" y="44">700</text>  
<text x="18" y="170" transform="rotate(-90 18 170)">Grain in store (thousand t)</text>  
</g>  
</svg>

Read the low points, not the peaks. A full storehouse just after harvest looks reassuring, but nearly all of that grain is already needed for the months ahead.

#### Abstract: the rule that always holds

For a closed system (no grain coming in or going out through trade):

$$
\text{closing stock} = \text{opening stock} + \text{harvest} - \text{use}
$$

The closing stock just before the next harvest is the carryover. **Use** means everything that leaves the store: food, animal feed, fuel, seed, and grain lost to rot and pests.

To compare places of different sizes, divide by annual use. The **stocks-to-use ratio** is:

$$
\text{stocks-to-use ratio} = \frac{\text{carryover stock}}{\text{annual use}}
$$

For the island at the start, 130 ÷ 520 = 0.25, or **25%**. To turn this into time, assuming use is spread evenly:

$$
\text{weeks of cover} = \text{ratio} \times 52 = 0.25 \times 52 = 13
$$

Unit check: dividing thousand tonnes by thousand tonnes per week leaves **weeks**.

A **buffer against shocks** is a reserve that absorbs a sudden, unwelcome change so that it does not pass straight through to users. Carryover stock does this job when a harvest falls short.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example

A country uses **26 million tonnes** of wheat a year and starts with a carryover of **6 million tonnes**. Assume no trade.

**Step 1. Find weekly use.** 26 ÷ 52 = 0.5 million tonnes a week.  
*Why:* this is the exchange rate between tonnes and time.

**Step 2. Year 1, harvest 27.** 6 + 27 − 26 = **7** million tonnes.  
*Why:* the harvest beat use by 1, so the extra goes into the store.

**Step 3. Convert.** 7 ÷ 26 ≈ 27%, and 7 ÷ 0.5 = **14 weeks**.  
*Why:* the ratio allows comparison, while weeks show how long people have.

**Step 4. Year 2, harvest 22.** Start from 7, not from the original 6. 7 + 22 − 26 = **3** million tonnes.  
*Why:* each year opens where the last one closed.

**Step 5. Convert.** 3 ÷ 26 ≈ 12%, and 3 ÷ 0.5 = **6 weeks**.  
*Why:* nobody had to use less, but 8 weeks of protection are gone.

#### Your turn (faded)

> [!question] Continue the ledger  
> **Year 3:** harvest 24, use 26.  
> Carryover = 3 + ____ − ____ = ____ ; weeks of cover = ____
>
> **Year 4:** the harvest is **28**, the biggest in this record. Use has also risen to **28**, because there are more people and more animals to feed.  
> Carryover = ____ ; ratio = ____ ; weeks of cover = ____
>
> Is the country safer after its record harvest than it was after Year 1?

> [!check]- Answer & Why  
> **Year 3:** 3 + 24 − 26 = **1** million tonnes. At 0.5 a week, that is **2 weeks**.
>
> **Year 4:** 1 + 28 − 28 = **1** million tonnes. The ratio is 1 ÷ 28 ≈ **3.6%**. Weekly use is now 28 ÷ 52 ≈ 0.54, so cover is about **1.9 weeks**.
>
> **Far less safe:** about 2 weeks against 14. The record harvest was only just enough for that year's larger use, so nothing was left over to rebuild the store. The same 1 million tonnes also covers slightly less time than before, because each week now takes more.

#### Misconception repair: "Each year's food comes only from that year's harvest"

**Why it feels right:** farming runs on seasons, and news reports lead with the size of the harvest.

**What actually happens:** food eaten just before a harvest must come from an earlier one. In your prediction, the island ate 520 while harvesting only 450. The other 70 was grown in earlier years. In a good year the reverse happens, and part of the harvest is saved for later.

So a harvest is a **flow into** a store, and people draw **from** the store. This leads to two consequences:

| Claim | Why it can mislead | What to check |
| --- | --- | --- |
| "The harvest fell, so people must go without." | Stocks may cover the gap. | Carryover compared with the shortfall |
| "The harvest was a record, so there is no problem." | Use may have grown, or the store may already be nearly empty. | Stocks-to-use ratio against its own past |

A related error is that **every food shortage is a farming failure**. Grain can sit in storage while some households or districts cannot get it, because it does not reach them or they cannot afford it. A national carryover figure shows that grain exists, not that it reaches people. "Food grown" and "food reaching buyers" remain separate questions.

For the 2008 rice puzzle, this means you should ask about stocks as well as the record harvest. Stocks are only one of the competing explanations, though, and they do not settle that case by themselves. Later units add others.

#### When the ledger goes below zero

A store cannot hold negative grain. If the formula gives a negative number, the carryover is **zero** and the negative amount is use that **did not happen**: someone or something went without.

Trouble also starts before zero. Some grain is always in trucks, mills and shop shelves, and it cannot all be drawn down without gaps appearing.

---

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> In your own words, why can a short harvest leave this year's meals unchanged yet make next year more dangerous?

> [!check]- Answer & Why  
> A strong answer links three steps. Stored grain fills the gap, so use stays the same. Filling the gap lowers the carryover. That lower carryover is next year's starting stock, so a second shortfall has less to absorb it.
>
> The key idea is that the shock is not erased. It is moved out of consumption and into the stock, where it stays until a good harvest rebuilds the store.

> [!question] 2. Apply it to a new case  
> A region uses **7.8 million tonnes** of maize a year and has a carryover of **1.2 million tonnes**. Assume no trade. About **0.3 million tonnes** is always tied up in trucks, mills and shops.
>
> **(a)** How many weeks of use does the carryover cover?  
> **(b)** This year's harvest is **6.9**. What is the new carryover, and how much of it can absorb another shock?  
> **(c)** Next year's harvest is **7.2**. What happens if use tries to stay at 7.8?  
> **(d)** An official then says, "Our warehouses are full again after harvest, so every district is secure." Give two problems with this.

> [!check]- Answer & Why  
> **(a)** Weekly use is 7.8 ÷ 52 = 0.15. Cover is 1.2 ÷ 0.15 = **8 weeks**, a ratio of about 15%.
>
> **(b)** 1.2 + 6.9 − 7.8 = **0.3** million tonnes, or **2 weeks**. All of it is tied up in the supply chain, so the **usable buffer is about zero**.
>
> **(c)** 0.3 + 7.2 − 7.8 = **−0.3**. This is impossible as a stock. Even if the store is emptied completely, use falls to 7.5, leaving **2 weeks** of normal use unmet. Keeping the usual 0.3 in trucks and shops would leave 0.6 unmet. The second harvest was better than the first short one, yet the shortage appears now because the buffer was already spent.
>
> **(d)** First, stocks are always high just after harvest. The fair comparison is the carryover just before the next one. Second, a regional total does not show whether grain reaches each district or whether households there can buy it.

---

### Retention Anchors

**Core primitives**

- **Carryover stock:** grain left from earlier harvests when the new one arrives.
- **Stocks-to-use ratio:** carryover ÷ annual use.
- **Buffer against shocks:** a reserve that absorbs a sudden shortfall.
- **Weeks of cover:** ratio × 52.

**Causal edges**

- Harvest above use → store rises → more protection next year.
- Harvest below use → store covers the gap → less protection next year.
- Use rises while stock stays the same → ratio and weeks of cover fall.
- Buffer exhausted → the next shortfall hits use directly.

**Boundary conditions**

- Weeks of cover assumes use is spread evenly through the year.
- With two harvests a year, the store has shorter gaps to bridge, so compare a ratio with the same system's own past.
- Trade adds another flow in and another flow out, which the closed-system formula leaves out.
- Stock figures are often estimates, since grain held on farms and in homes is hard to count.
- Bigger stocks are not free: storage costs money and some grain spoils. No single ratio is right for every place.

**One question to carry forward:** when someone quotes a harvest, ask, *"How much was already in the store, and how fast is it being used?"*
