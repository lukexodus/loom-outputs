## Two Stalls, One Street

### Advance Organizer

You have studied decisions where you could treat your surroundings as given. This chapter drops that comfort.

| Setting | What your decision has to track |
| --- | --- |
| One stall among hundreds | The going market price, which you barely affect |
| The only stall in town | Your customers' willingness to pay |
| **Two stalls side by side** | **Your customers and what the other stall does, while it watches you** |

The problem to solve: you cannot work out whether a price cut pays until you know what your rival charges, and your cut may change what your rival wants to charge.

**Refresher:** In *One More Trip: Deciding at the Margin*, you compared what a change brings in with what it costs. Here you will make that comparison using a table, read by row and column.

> [!question] Entry Prediction  
> Ana and Ben run neighbouring juice stalls. Both charge $6 a cup, and each sells 50 cups a day. A cup costs $2 to make, so each keeps $4 per cup, or $200 a day.
>
> Ana is thinking of charging $4. **If Ben stays at $6**, she would sell 110 cups.
>
> What will Ana earn per day after cutting?  
> (a) $220 (b) More than $220 (c) We cannot tell yet
>
> Commit to an answer before reading on.

> [!check]- Answer & Why  
> **(c).** The $220 figure (110 cups × $2 kept) is true only if Ben does nothing. Ben loses most of his customers when Ana cuts, so he has a reason to act. You need to know what is best for *him* before you can say what Ana ends up with. If you chose (a), you held your rival still. This unit shows how to check that.

### Intuition to Formalism

#### The concrete story

Ana and Ben each choose one of two prices, $6 or $4. Assume each cares only about today's profit, meaning the amount kept per cup times the cups sold.

Ana has loyal regulars. Ben has fewer, so he suffers badly if he is the expensive stall.

| Ana charges | Ben charges | Ana: cups, profit | Ben: cups, profit |
| --- | --- | --- | --- |
| $6 | $6 | 50 cups, $200 | 50 cups, $200 |
| $6 | $4 | 35 cups, $140 | 80 cups, $160 |
| $4 | $6 | 110 cups, $220 | 15 cups, $60 |
| $4 | $4 | 60 cups, $120 | 70 cups, $140 |

Notice that knowing Ana's price alone does not tell you her profit. At $6 she might earn $200 or $140. Ben is in the same position.

This is **strategic interdependence**: each side's result depends on its own choice *and* the other's choice, and each knows this.

#### The picture: a payoff table

A **payoff** is what a decision-maker ends up with, here daily profit. A **payoff table** puts one side's choices in the rows, the other's in the columns, and both payoffs in each cell.

In every cell, the **first number is Ana's** (rows) and the **second is Ben's** (columns).

|  | Ben: $6 | Ben: $4 |
| --- | --- | --- |
| **Ana: $6** | 200, 200 | 140, 160 |
| **Ana: $4** | 220, 60 | 120, 140 |

#### Worked example: marking the best replies

A **best response** (or *best reply*) is the choice that gives you the highest payoff **for one particular choice by your rival**. Mark each with ★.

**Step 1. Suppose Ben charges $6.** Look only at the left column, because Ana is asking what to do in that situation. Compare her numbers: 200 for $6 and 220 for $4. Her best reply is **$4**.

**Step 2. Suppose Ben charges $4.** Look only at the right column. Ana gets 140 for $6 and 120 for $4. Her best reply is **$6**.

**Step 3. Suppose Ana charges $6.** Now Ben is the one choosing, so look only along the top row and compare *second* numbers: 200 and 160. His best reply is **$6**.

**Step 4. Suppose Ana charges $4.** Along the bottom row, Ben gets 60 or 140. His best reply is **$4**.

|  | Ben: $6 | Ben: $4 |
| --- | --- | --- |
| **Ana: $6** | 200, 200★ | 140★, 160 |
| **Ana: $4** | 220★, 60 | 120, 140★ |

**Step 5. Say each star as an "if… then" sentence.** For example: "If Ben charges $4, Ana does best at $6." A star describes a reply to a situation. By itself it does not say that the situation will happen.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 420 265" role="img" aria-label="Best reply arrows (svg_diagram): Ana compares up and down within a column, Ben compares left and right within a row" style="max-width:100%;height:auto">  
 <title>Best-reply arrows (svg_diagram)</title>  
 <g fill="none" stroke="currentColor" stroke-width="1">  
 <rect x="110" y="55" width="280" height="160" />  
 <line x1="250" y1="55" x2="250" y2="215" />  
 <line x1="110" y1="135" x2="390" y2="135" />  
 </g>  
 <g fill="currentColor" font-size="14" text-anchor="middle">  
 <text x="210" y="18">Best-reply arrows (svg_diagram)</text>  
 <text x="180" y="45">Ben $6</text>  
 <text x="320" y="45">Ben $4</text>  
 <text x="60" y="100">Ana $6</text>  
 <text x="60" y="180">Ana $4</text>  
 <text x="145" y="100">200</text>  
 <text x="215" y="100">200</text>  
 <text x="285" y="100">140</text>  
 <text x="355" y="100">160</text>  
 <text x="145" y="180">220</text>  
 <text x="215" y="180">60</text>  
 <text x="285" y="180">120</text>  
 <text x="355" y="180">140</text>  
 <text x="210" y="235" font-size="12">Solid: Ana compares within a column</text>  
 <text x="210" y="255" font-size="12">Dashed: Ben compares within a row</text>  
 </g>  
 <g stroke="currentColor" stroke-width="2" fill="none">  
 <line x1="145" y1="108" x2="145" y2="163" marker-end="url(#brhead)" />  
 <line x1="285" y1="163" x2="285" y2="108" marker-end="url(#brhead)" />  
 <line x1="340" y1="74" x2="230" y2="74" stroke-dasharray="6 4" marker-end="url(#brhead)" />  
 <line x1="230" y1="201" x2="340" y2="201" stroke-dasharray="6 4" marker-end="url(#brhead)" />  
 </g>  
</svg>

Each arrow points toward the better payoff for the side doing the choosing.

#### The invariant rule

> **To find your best reply, hold one rival choice fixed, compare only your own payoffs, and pick the largest. Then repeat for every other rival choice.**

Holding the rival fixed is a **temporary step in the calculation**. It is not a claim that the rival will stay there.

### First-Principles Mechanism & Misconceptions

#### Why Ana's best reply changes

Cutting a price has two effects you already know: you sell more cups, but you keep less on the cups you would have sold anyway. Ben's price changes the size of both.

| Ana cuts $6 → $4 when Ben charges | Gain from extra cups | Loss on earlier cups | Net |
| --- | --- | --- | --- |
| $6 | 60 × $2 = $120 | 50 × $2 = $100 | **+$20** |
| $4 | 25 × $2 = $50 | 35 × $2 = $70 | **−$20** |

When Ben is expensive, a cut draws a large crowd away from him. When Ben is already cheap, there are fewer customers to win, and Ana mostly ends up discounting her regulars.

#### Misconception: "My rival's choice stays fixed whatever I do"

**Predict.** Ana and Ben are both at $6. Ana reasons: "Cutting takes me from $200 to $220. I gain $20."

**Refute.** After her cut, Ben compares $60 (stay at $6) with $140 (move to $4). He moves. Ana then earns **$120**, which is $80 *less* than where she started.

```mermaid
flowchart TD
    A["Both charge 6<br/>Ana earns 200"] -->|"Ana cuts to 4"| B["First-order effect<br/>Ben held still: Ana earns 220"]
    B -->|"Ben compares 60 with 140"| C["Ben's best reply: cut to 4"]
    C -->|"Second-order effect"| D["Ana earns 120"]
```

**Repair.** Before judging your own move:

1. Name the move you are considering.
2. Find your rival's best reply to it, using *their* payoffs.
3. Read your payoff in the cell where that lands.

Ana can respond again. Against Ben at $4, her best reply is $6. A best reply is always tied to what the other side is currently assumed to be doing.

#### Where the method applies, and where it stops

- **The rival must be able to respond.** If Ben has signed a contract fixing his price this month, holding it fixed is correct for this month.
- **The payoffs must capture what each side cares about.** A seller who also values keeping staff busy may reply differently from what profit alone suggests.
- **The numbers are usually estimates.** A real seller rarely knows a rival's costs exactly, so a predicted reply can be wrong.
- **Ties are possible.** If two choices pay equally, both are best replies.
- **One side's gain need not equal the other's loss.** The cell totals here range from $260 to $400.

### Contrasting Cases

| Case | Does a particular other party choose a reply that matters? | How to treat it |
| --- | --- | --- |
| Two juice stalls set prices | Yes, each wins or loses the other's customers | Payoff table |
| Two delivery apps set pay per trip | Yes, couriers can drift to the better-paying app | Payoff table, with pay as the choice |
| **Non-example:** one of thousands of rice farmers chooses how much to sell | No, one farm's choice barely affects any other | Treat the market price as given |
| **Non-example:** a vendor decides whether to stock umbrellas | No, the weather does not react to the vendor | Weigh outcomes by their chances |

Both non-examples involve something uncertain or outside your control. That alone does not make a situation strategic.

#### Faded example: two food trucks

Cora and Dev each park for lunch at the Park or the Station. Payoffs are daily profit in dollars, listed as (Cora, Dev).

|  | Dev: Park | Dev: Station |
| --- | --- | --- |
| **Cora: Park** | 90, 80 | 150, 200 |
| **Cora: Station** | 220, 140 | 130, 110 |

The first reply is done for you: if Dev is at the Park, Cora compares 90 with 220, so she goes to the **Station**.

> [!question] Finish the marking  
> Find (1) Cora's best reply if Dev is at the Station, (2) Dev's best reply if Cora is at the Park, and (3) Dev's best reply if Cora is at the Station.

> [!check]- Answer & Why
>
> 1. **Park**, since 150 > 130. Read down the Station column using Cora's first numbers.
> 2. **Station**, since 200 > 80. Read across the Park row using Dev's second numbers.
> 3. **Park**, since 140 > 110. Read across the Station row.
>
> Here each truck does best by going where the other is not. "The Station is busier, so always go there" fails because the value of a spot depends on who else is in it.

### Exit Check (Unassisted Production)

Answer each one without looking back.

> [!question] 1. Mechanism recall  
> How do you find the *column* player's best replies? Why can the answer differ from one row to another?

> [!check]- Answer & Why  
> Take one row at a time, which fixes the other side's choice. Compare only the column player's (second) numbers along that row and mark the largest. Repeat for each row. The answer can differ because the other side's choice changes what each of your options brings in, such as how many customers a price cut can win.

> [!question] 2. Discrimination  
> Which situation shows strategic interdependence?  
> (a) A café stocks soup based on the chance of cold weather.  
> (b) One of thousands of tomato growers picks how many crates to bring.  
> (c) The only two cinemas in a town set their Tuesday ticket prices.  
> (d) A shop with no nearby rival picks its price.

> [!check]- Answer & Why  
> **(c).** Each cinema's sales depend on the other's price, and each can react. In (a) the weather does not choose a reply. In (b) no particular rival responds to one grower. In (d) the shop still faces customers who react, but there is no rival whose choice it must anticipate.

> [!question] 3. Novel transfer  
> Two delivery apps, Swift and Dash, choose courier pay of $5 or $4 per trip. Payoffs are daily profit in hundreds of dollars, listed as (Swift, Dash).
>
|  | Dash: $5 | Dash: $4 |
| --- | --- | --- |
| **Swift: $5** | 30, 30 | 18, 35 |
| **Swift: $4** | 24, 28 | 20, 26 |
>
> Both pay $5. A Dash manager says, "Cut to $4 and our profit rises from 30 to 35."  
> (a) Test the claim.  
> (b) Would your advice change if Swift had promised its couriers $5 for the whole year?  
> (c) What happens to the table if a city rule requires at least $5 per trip?

> [!check]- Answer & Why  
> (a) The 35 assumes Swift stays put. If Dash pays $4, Swift compares 18 (stay at $5) with 20 (move to $4), so it cuts. Dash then earns **26**, below the original 30. Swift's reply turns an apparent gain into a loss.
>
> (b) **Yes.** Swift cannot respond this year, so holding it at $5 is now correct, and cutting raises Dash's profit from 30 to 35. The mistake is *assuming* a rival is fixed without a reason.
>
> (c) Both $4 options disappear, leaving only the (30, 30) cell. The rule removes the chance to undercut on pay. It does not show that couriers are better off in every way: the apps could still adjust the number of shifts or other terms, which this table leaves out.

> [!question] 4. Spiral link  
> (a) Ana has already paid this month's stall rent, with no refund. It works out to $50 a day. Does that change any of her best replies?  
> (b) In her move from $6 to $4, which is the first-order effect and which is the second-order effect?

> [!check]- Answer & Why  
> (a) **No.** The rent is a sunk cost (*One More Trip*). Subtracting 50 from every one of Ana's payoffs lowers them all equally, so whichever number was larger in a column stays larger.
>
> (b) The first-order effect is the direct gain from more cups with Ben unchanged: $200 to $220. The second-order effect is Ben's reaction, which drops her to $120. As in *Four Markets That Surprise Us*, stopping at the direct effect can get even the direction of the result wrong.

### Retention Anchors

**Primitives**

- **Strategic interdependence:** my payoff depends on your choice, yours depends on mine, and we both know it.
- **Payoff table:** rows are one side's choices, columns are the other's, and each cell holds (row payoff, column payoff).
- **Best response:** my highest-paying choice for one given rival choice.

**Causal edges**

- Rival's choice → changes what each of my options pays → can change my best reply.
- My move → changes my rival's payoffs → may change their choice → changes my result.

**Refuted misconception**

- "My rival stays put." Check the rival's best reply before counting your gain.

**Next:** In *Dominance and Nash Equilibrium*, you will use these stars to ask which choices make sense and where two rivals might settle.
