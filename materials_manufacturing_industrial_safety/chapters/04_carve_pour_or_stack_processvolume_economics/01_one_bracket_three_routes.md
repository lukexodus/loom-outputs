## One Bracket, Three Routes

### Advance Organizer

So far you have asked **why parts break**. This chapter asks **how to make them**, and what each way of making them uses up.

Here is the problem. An L-shaped aluminum **bracket** (a small angled piece that holds one thing to another) supported a vibrating motor, and after months of service it snapped. Its broken face showed curved step lines spreading from the sharp inside corner, then a rough final patch. That is the pattern of a crack that started at a notch, grew with each load cycle, and ended in sudden fracture.

The redesign has a **fillet**, which is a rounded inside corner, so the force flow crowds less there. Now someone has to make the new brackets. There are three basic routes: **cut** the shape out, **pour** it, or **build it up**.

> [!question] Entry Prediction  
> The drawing and the aluminum are the same for two orders. Order A is for 2 brackets. Order B is for 2,000.
>
> Will the same manufacturing method be the sensible choice for both? Commit to an answer and one reason.

> [!check]- Answer & Why  
> Often it will not. The shape is identical, but some things are used up **once per order** and others **again for every bracket**. Changing the quantity changes which of these matters most. If you answered "same method, because it is the same shape", keep that answer in mind. You will test it below.

### Intuition to Formalism (Concreteness Fading)

#### Stage 1: Follow the metal

A quick refresher: atoms behave as if joined by springs. Heating makes them shake harder, and at the melting point they shake enough to leave their fixed places, so the solid flows.

Each leg of our bracket is 60 mm long and 10 mm thick, and the bracket is 40 mm wide.

**Route 1: Machining (subtractive).** *Machining* means making a shape by cutting material away from a larger solid piece.

1. Clamp a solid aluminum block, 60 × 60 × 40 mm. *Why:* the block must contain the whole bracket, and it must not move while being cut.
2. Run a spinning cutter, harder than aluminum, through the unwanted region. *Why:* the harder tool forces the softer metal to deform and tear away as curled shavings called **chips**.
3. Stop when only the L remains, with its rounded corner.

What did it spend? The block holds $60 \times 60 \times 40 = 144{,}000$ mm³. The L has a side-face area of $(60 \times 10) + (50 \times 10) = 1{,}100$ mm², so its volume is $1{,}100 \times 40 = 44{,}000$ mm³. That leaves **100,000 mm³ of chips**, more than twice the bracket itself. Chips can be remelted, but you already bought that metal and spent time cutting it off.

**Route 2: Casting (formative).** *Casting* means making a shape by pouring liquid material into a hollow form, called a **mold**, and letting it solidify.

1. First make a steel mold in two halves with a bracket-shaped hollow. *Why:* a liquid has no shape of its own, and two halves can open to release the part.
2. Heat aluminum to about 700 °C and pour it in. *Why:* this is above its melting point, so it flows, while the steel mold (melting near 1,500 °C) stays solid.
3. Let it cool, open the mold, and cut off the **feed stub**, the metal that froze in the pouring channel.
4. Close the same mold and pour again.

What did it spend? **A mold**, made before the first bracket exists. After that, each bracket needs little more than its own metal and a few minutes. The stub can be remelted.

**Route 3: Additive manufacturing.** *Additive manufacturing* (often called 3D printing) means building a part by adding material layer by layer, following a computer model. For metal, one common method uses powder and a laser.

1. Spread a very thin layer of aluminum powder on a flat plate. *Why:* a thin layer can be melted all the way through.
2. A laser melts only the spots that belong to the bracket. *Why:* melted powder freezes onto the layer below, while untouched powder stays loose.
3. Lower the plate, spread more powder, and repeat. At 0.03 mm per layer, a 60 mm tall bracket takes **2,000 layers**.
4. Cut off the **supports**, thin temporary struts that held up overhanging areas.

What did it spend? **Machine hours, again for every bracket.** It needs no mold.

<!-- tapestry-visual:start id=ch04.it01.v1 -->
![Three panels of the same L-shaped bracket. It is cut from a solid block next to a pile of chips, removed from a two-part mold with a feed stub attached, and built in layers in a powder bed with support struts under its overhanging leg.](Attachments/ch04_it01_v1.jpg)
*One bracket, three routes: carve it from a block, pour it into a mold, or build it layer by layer.*
<!-- tapestry-visual:end id=ch04.it01.v1 -->

#### Stage 2: Draw the pattern

In the picture, look for what is left over or must exist first: the **waste chips** beside the **solid block**, the **split mold** and **feed stub**, and the **printed layers** and **supports**. The diagram below shows which steps repeat.

```mermaid
flowchart TB
    subgraph M["Machining: remove"]
        A1["Solid block"] --> A2["Cut metal away"]
        A2 --> A3["Bracket"]
        A2 --> A4["Chips, every bracket"]
    end
    subgraph C["Casting: fill"]
        B0["Make mold, once"] --> B2["Pour into mold"]
        B1["Melt metal"] --> B2
        B2 --> B3["Cool, open, cut off stub"]
        B3 --> B4["Bracket"]
        B3 -. "reuse the mold" .-> B2
    end
    subgraph P["Additive: build up"]
        P1["Spread powder layer"] --> P2["Laser melts the shape"]
        P2 -- "about 2,000 layers" --> P1
        P2 --> P3["Bracket"]
    end
```

#### Stage 3: Tally an order

The times below are **invented for illustration**. They are counted as "workshop hours", which pretends an hour costs the same on every machine. Smaller preparation jobs and material prices are left out.

| Route | Used once per order | Used for each bracket |
| --- | --- | --- |
| Machining | nothing counted | 0.5 h of cutting |
| Casting | 40 h to make the mold | 0.05 h (3 minutes) |
| Additive | nothing counted | 5 h of printing |

**Worked example, 2 brackets:**

- Machining: $2 \times 0.5 = 1$ h
- Casting: $40 + (2 \times 0.05) = 40.1$ h, because the whole mold must be made even for two parts
- Additive: $2 \times 5 = 10$ h

Machining uses the fewest hours.

> [!question] Faded example: now you finish Order B  
> For **2,000 brackets**, find the hours for each route. Then find the mass of chips from machining, using 1 cm³ = 1,000 mm³ and 2.7 g per cm³ of aluminum.

> [!check]- Answer & Why
>
> - Machining: $2{,}000 \times 0.5 = 1{,}000$ h
> - Casting: $40 + (2{,}000 \times 0.05) = 140$ h
> - Additive: $2{,}000 \times 5 = 10{,}000$ h, more than a year of nonstop printing on one printer
>
> Each bracket gives $100$ cm³ of chips, or $270$ g. For the order that is $540{,}000$ g, or **540 kg**.
>
> Casting now wins by a wide margin. The mold took the same 40 hours as before, but 2,000 brackets benefit from it, and each one after that takes only minutes.

#### The rule to keep

> Choose in two passes. **First:** which routes can make this shape in this material? **Second:** for this quantity, which of those uses up the least?

### First-Principles Mechanism & Misconceptions

#### Why each route spends what it spends

| Route | Physical cause | Consequence |
| --- | --- | --- |
| Machining | The block is solid everywhere, so every unwanted region must be cut free, using force over a distance (work) | Deeper hollows mean more chips and more cutting |
| Casting | Liquid takes the shape of its container | The container must be made first, but it shapes the whole part in one pour |
| Additive | The laser melts only a tiny spot at any instant | All the bracket's metal is melted bit by bit, every time |

#### Boundary conditions

- **Shape can rule a route out.** A cutter must be able to reach every surface it cuts. A cast part must be able to come out of its mold. Printed supports must be somewhere you can remove them.
- **Material can rule a route out.** A steel mold works for aluminum because of the large gap in melting temperatures. Metals that melt much hotter, such as steel, are often cast in sand molds instead.
- **Not every mold is reused.** A sand mold is broken to free the part, so a new one is pressed each time around a reusable model of the part. Some of the "mold spend" then repeats.
- **No route repairs a bad design.** The old bracket failed from a sharp corner under cyclic loading. All three new versions need the rounded corner.

#### Misconception: "The shape decides the best process, whatever the quantity"

**Predict.** A colleague says, "It's a simple L-shape. Simple shapes get machined. The order size doesn't matter."

**Refute.** Your tally used one shape throughout. At 2 brackets, machining took 1 h and casting 40.1 h. At 2,000, machining took 1,000 h and casting 140 h. The shape never changed, yet the better choice flipped.

**Repair.** Shape and material decide which routes are **possible**. Quantity helps decide which possible route is **sensible**.

A related trap is to assume that printing gets quick for big orders because it needs no mold. In our example the 2,000th bracket takes about as long as the first. Printing several together can share some powder-spreading time, but each bracket's metal still has to be melted spot by spot.

### Contrasting Cases

| Situation | Sensible first choice | Deciding reason |
| --- | --- | --- |
| One replacement bracket for an old pump, needed in solid aluminum | Machining | A single part does not justify making a mold, and the flat faces are easy to reach |
| 5,000 identical brackets for a shelving product | Casting | One mold serves thousands of pours |
| 3 brackets with winding cooling passages sealed inside | Additive | A cutter cannot reach the passages, while layers can be built around them (loose powder needs an exit hole) |
| **Non-example:** two flat plates welded into an L | None of the three as defined here | This is **joining**. Weld metal is added, but the bracket's shape was not built up layer by layer from a model |

These are starting judgments. Strength requirements, available equipment and prices can change them.

### Exit Check (Unassisted Production)

Answer from memory before opening each block.

> [!question] 1. Mechanism recall  
> For each of the three routes, say how the shape is created and what is characteristically used up.

> [!check]- Answer & Why
>
> - **Machining** removes material from a solid. It uses cutting time and turns metal into chips, for every part.
> - **Casting** fills a mold with liquid that solidifies. It needs the mold first, then little for each part when the mold is reusable.
> - **Additive manufacturing** adds layers. It uses machine hours for every part, with some waste in supports.
>
> The difference that matters is *when* the spending happens: before the order starts, or again with each part.

> [!question] 2. Discrimination  
> Name the route for each.  
> (a) A spinning rod is shaved by a cutting tool into a stepped shaft.  
> (b) Liquid bronze is poured into a hollow form to make a bell.  
> (c) A nozzle lays melted plastic in stacked lines to form a clip.  
> (d) Six holes are drilled into a flat plate.

> [!check]- Answer & Why  
> (a) Machining, because material is removed.  
> (b) Casting, because a liquid takes the shape of a mold.  
> (c) Additive, because the part is built layer by layer. Laser and powder are only one way to do it.  
> (d) Machining. Drilling removes material as chips, even though the plate's outline is unchanged.

> [!question] 3. Novel transfer  
> A valve handle can be machined (1 h each) or cast (60 h to make the mold, then 0.1 h each). Which uses fewer hours for 10 handles, and for 500? What does this say about "choose by shape"?

> [!check]- Answer & Why  
> **10 handles:** machining takes $10$ h and casting takes $60 + 1 = 61$ h, so machine them.
>
> **500 handles:** machining takes $500$ h and casting takes $60 + 50 = 110$ h, so cast them.
>
> The handle's shape is the same in both orders, so shape alone cannot settle the choice. This tally covers hours only. Material and hourly prices could shift where the advantage changes.

> [!question] 4. Spiral link: atoms on springs  
> Using atomic motion, explain why casting lets aluminum fill a shaped hollow, and why the steel mold does not flow with it.

> [!check]- Answer & Why  
> Heating makes atoms shake harder. At about 700 °C, aluminum atoms move enough to leave their fixed places and slide past one another, so the metal flows into the hollow. The same temperature is far below steel's melting point, so steel's atoms stay in place and the mold keeps its shape. On cooling, the aluminum atoms settle into fixed positions again, forming crystal grains in the shape of the hollow.

### Retention Anchors

**Primitives**

- **Machining:** remove material from a solid; chips and cutting time.
- **Casting:** fill a mold and solidify; mold first, then quick repeats.
- **Additive manufacturing:** build in layers; machine hours each time.

**Causal edges**

- Liquid has no shape of its own → casting needs a mold.
- A reusable mold serves many parts → larger quantities favor casting.
- Printing melts each part bit by bit → a bigger order does not give you a shortcut like a reusable mold does.
- Shape and material limit the options → quantity helps choose among them.

**Refuted**

- "The shape picks the process, whatever the quantity."
- "No mold means printing stays quick for large orders."

**Next:** you will turn this tally of what gets used up into money per bracket.
