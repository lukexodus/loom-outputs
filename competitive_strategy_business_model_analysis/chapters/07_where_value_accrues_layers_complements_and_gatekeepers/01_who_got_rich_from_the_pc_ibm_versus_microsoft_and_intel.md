## Who Got Rich From the PC? IBM Versus Microsoft and Intel

### Advance Organizer

You have asked whether a company has a moat, and how much of the value it creates it can keep. This unit asks a narrower question: **when one product is built from parts made by different firms, which part gets the money?**

This matters for company pitches. "Our name is on the product" sounds like a strong position, but it can be a very weak one.

Two ideas to carry in:

- **Added value** is what would vanish from the total if you walked away. If others can fill your place just as well, yours is small.
- **Leaks**, as with airlines, mean an industry can create great value while its firms keep little of it.

> [!question] Entry Prediction  
> In 1981, IBM, then the giant of the computer industry, launched the IBM PC. Machines built on its design went on to sell in enormous numbers.
>
> By the late 1990s, who do you think earned the fattest profit margins from this?
>
> 1. IBM, which created the design
> 2. The firms assembling and branding the most PCs
> 3. Suppliers of certain things *inside* other firms' PCs
>
> Pick one and write down your reason before opening the answer.

> [!check]- Answer & Why  
> **Option 3.** Microsoft, which supplied the operating system, and Intel, which supplied the main chip, earned far higher margins than the PC makers. Their names mattered less than this: a PC maker could swap almost any other part, but swapping these two risked a machine that would not run the buyer's software.

---

### Intuition to Formalism

#### The concrete story

To build its PC quickly, in about a year, IBM mostly used parts from outside suppliers:

- The **processor** (the chip that does the calculating) came from Intel.
- The **operating system** (the software that runs the machine, and that other programs are written to work with) came from Microsoft. Microsoft kept the right to sell it to other PC makers too.

IBM also published detailed technical information. It did keep legal ownership of one small built-in program, the **BIOS**, which starts the machine and handles basic communication with the hardware.

Rivals, Compaq among them, wrote their own BIOS that behaved the same way without copying IBM's code. They could then buy an Intel-compatible chip, license Microsoft's system, and sell a **clone**: a machine that ran the same software as IBM's.

IBM had started the standard but could not hold it. In 1986, Compaq shipped a PC with Intel's newer 386 chip before IBM did. In 1987, IBM tried to regain control with a new internal design, and much of the industry did not follow. In 2005, IBM completed the sale of its PC business to Lenovo.

#### The picture: open the box

A **layer** is one slice of a product that could be supplied by a separate firm. In the exploded view below, ask of each layer: *could the PC maker buy this from someone else without the buyer losing anything they care about?*

<!-- tapestry-visual:start id=ch07.it01.v1 -->
![Exploded 1990s desktop PC. The processor and operating system disk are highlighted as control points. Memory, hard drive, power supply and monitor are marked as having many suppliers. The case carries a blank maker's badge.](Attachments/ch07_it01_v1.webp)
*The name on the box is not where the hardest-to-replace parts come from.*
<!-- tapestry-visual:end id=ch07.it01.v1 -->

#### Three new terms

**Modular versus integrated design.** A *modular* product is split into parts that connect through agreed rules (an **interface**, like the shape of a plug), so one supplier's part can be swapped for another's. An *integrated* product has parts designed around each other, so you cannot swap one without reworking the rest. The IBM-compatible PC was largely modular.

**Layer commoditization.** A layer becomes a commodity: several suppliers meet the same interface, buyers choose mostly on price, and profit erodes toward the cost of capital.

**Control point.** A layer that the other layers are built to work with, *and* whose supplier is very hard to swap out. Holding it lets a firm keep a fat margin.

#### Worked example: follow the money

The numbers below are **invented for teaching**, not historical data. A PC maker sells a desktop for $2,000.

| Layer | Price of this layer | Seller's profit | Margin | Real substitutes |
| --- | --- | --- | --- | --- |
| Processor | $300 | $120 | 40% | Few |
| Operating system | $60 | $30 | 50% | Very few |
| Memory | $200 | $10 | 5% | Many |
| Hard drive | $200 | $10 | 5% | Many |
| Monitor, case, other parts | $840 | $42 | 5% | Many |
| PC maker (whole machine) | $2,000 | $100 | 5% | Many |

**Step 1: Split the product into layers.** *Why:* "the PC industry is profitable" hides big differences between sellers.

**Step 2: Count real substitutes.** *Why:* a substitute counts only if switching to it does not break something the buyer values. A different hard drive runs the same programs. A different operating system may not.

**Step 3: Add up the profit.** Total profit is $120+30+10+10+42+100 = 312$ dollars.

**Step 4: Compare share of price with share of profit.** The processor and operating system are $360 / 2000 = 18\%$ of the price but take $150 / 312 \approx 48\%$ of the profit. *Why it matters:* revenue passes *through* the PC maker. It does not stay there.

#### Faded example: your turn

> [!question] Fill in steps 2 to 4  
> Invented case: **CupCo** sells a coffee system.
>
> - The machine is built by a contract factory (a firm that manufactures for other brands). Dozens of factories could do it.
> - The capsule shape is patented by a firm called SealCo. Machines accept only that shape, and households already own these machines.
> - Coffee beans come from many roasters.
> - Retailers of many kinds sell the capsules.
>
> Which layer is the control point, and which layers should have thin margins? Name one event that would end the control point.

> [!check]- Answer & Why  
> **SealCo's capsule design is the control point.** Machines are built around it (others depend on it), and an owner cannot use another shape without replacing the machine (hard to swap). The factory and the roasters face many substitutes, so expect thin margins. Retail is also likely thin here, since many shops can sell the same capsules.
>
> **What would end it:** the patent expires, or courts allow compatible capsules, and several firms start making them. The capsule layer would then commoditize, just as clones did to IBM's machine. CupCo's own margin depends on something this description does not give you, such as whether buyers will pay extra for its brand.

#### The abstract rule

For each layer, ask two questions:

|  | Supplier is **easy** to swap | Supplier is **hard** to swap |
| --- | --- | --- |
| **Others must be built around it** | Shared standard: usually thin | **Control point: predict fat** |
| **Others barely depend on it** | Commodity: predict thin | Niche: may earn well, but little hold over the rest |

---

### First-Principles Mechanism & Misconceptions

#### Why the money settled there

The key was a loop between users and software writers, a **cross-side network effect**:

```mermaid
graph TD
    A["More PCs use the Microsoft system and Intel-compatible chips"] --> B["More software is written for that pair"]
    B --> C["Buyers insist on a PC that runs that software"]
    C --> A
    C --> D["Any compatible box will do"]
    D --> E["PC makers compete on price: thin margins"]
    C --> F["System and chip are hard to swap: fat margins"]
```

The buyer's loyalty was to **running their software**, not to IBM. Every extra clone maker pushed PC prices down, which sold more PCs, and each one needed an operating system and a compatible chip.

The two control points were not equally tight. IBM had required Intel to allow a second maker of its early chip. With the 386, Intel kept production to itself. Other firms still sold compatible chips, so Intel was *hard* to replace, not impossible.

Rounded whole-company operating margins (profit from running the business, as a share of revenue) from the late 1990s show the gap: Microsoft about 50%, Intel about 40%, Dell, a leading PC maker, about 11%. These firms also sold other things, so treat this as supporting evidence, not a measurement of each layer.

#### Misconception 1: the assembler or brand earns the most

> [!question] Predict  
> A founder says: "Customers pay *us* the full price and see *our* logo, so we capture the most value." What is wrong with this?

> [!check]- Answer & Why  
> **Refute:** collecting the price is not the same as keeping it. In the worked example, the PC maker collected $2,000 and kept $100. IBM's logo did not stop buyers from choosing a compatible machine.
>
> **Repair:** apply added value. If this maker vanished, would buyers lose much? If a near-identical box is available, no. A brand earns a premium only if buyers will actually pay more for it, or if the firm also holds a control point.

#### Misconception 2: opening a standard helps every layer equally

> [!question] Predict  
> Once many firms could build IBM-compatible PCs, the market grew. Did that growth help IBM, the clone makers, Microsoft and Intel about equally?

> [!check]- Answer & Why  
> **Refute:** no. A bigger market helped the control points sell more while keeping their hold. In the assembly layer, the same openness invited rivals, which pushed prices and margins down. IBM got a smaller slice of the thing it had started.
>
> **Repair:** when a standard opens, ask two separate questions for each layer: *does total volume grow?* and *does the number of substitutes here grow?* A layer can gain on the first and lose badly on the second.

#### Three related traps

- **Running well is not the same as holding a position.** PC makers became much better at building machines, but rivals improved too, and much of the gain passed to buyers as lower prices. Dell's direct selling was a real strategic difference and helped it beat peers, yet it did not turn assembly into a control point.
- **Starting first is not keeping it.** IBM's launch set the standard, and others then built businesses on it.
- **A network effect has borders.** Microsoft's loop was powerful on PCs, but it did not carry over to phones, where its Windows Phone effort failed.

#### Where the rule stops

- **Thin margin does not always mean a bad business.** A firm needing little invested capital can earn a high return on capital on a thin margin. Dell did this for years, partly by collecting from customers before paying suppliers.
- **A control point has a kill condition.** It weakens if the other layers stop needing it, for example if the software people care about runs the same on any system.
- **Essential is not enough.** A PC cannot run without memory, but in the 1990s many firms could supply it.

---

### Contrasting Cases

| Case | Design | Who holds the control point? | Predicted result for the name on the box |
| --- | --- | --- | --- |
| IBM-compatible PC | Modular | Operating system and chip suppliers | Thin margins |
| Apple iPhone | Largely integrated | Apple, which controls the operating system and designs the main chip | Fat margins |
| Typical Android phone brand | Shares a system others also use | Not the phone brand | Pressure toward thin margins |
| **Non-example:** PC memory | Modular, standard interface | No one in this layer | Essential, but not a control point |

**iPhone against Android brands** shows that the brand on the box *can* earn the most. Apple does so while holding hard-to-swap layers itself. Many Android phone makers have struggled, and LG left the business in 2021. Samsung shows the limit of a one-factor reading: its scale and its own component businesses also matter.

**A direct-to-consumer case (invented):** a blender brand sells online, buys motors, jars and blades that any rival can also buy, and wins customers through paid ads. Its website looks like control, but every layer it shows you can be copied, and its customer access is rented. Predict thin margins unless it can show that buyers return and pay more.

Integration is not automatically better. It can mean higher fixed costs and slower spread than an open design. An integrated product that few people want has no margin to protect.

---

### Exit Check

Answer from memory before opening each one.

> [!question] 1. Mechanism recall  
> In three sentences or fewer: why did clones hurt IBM but help Microsoft?

> [!check]- Answer & Why  
> Clones gave buyers many substitutes for IBM's machine, so assembly commoditized. Buyers still needed software compatibility, and Microsoft supplied the system that provided it. Each clone sold was therefore a lost or price-pressured sale for IBM and a paying one for Microsoft.

> [!question] 2. Discrimination  
> Which is most likely a control point?
>
> - (a) A battery cell used in every device, made by eight firms to the same specification
> - (b) A payment system run by one firm, which shops' checkout software is built around and costly to replace
> - (c) The assembler with the largest market share, using parts and designs that rivals can also get

> [!check]- Answer & Why  
> **(b).** Others are built around it *and* it is hard to swap. (a) is essential but interchangeable. (c) is large, but market share alone does not remove substitutes, though scale could still give (c) a cost advantage.

> [!question] 3. Novel transfer  
> Pitch: "**VoltWay** will be the Microsoft of e-bikes, because our logo is on every bike we sell. We design the frame. Motor, battery and control software come as one system from **DriveCore**. Our frames fit only that system, and repair shops are trained on DriveCore's software. Tires, brakes and saddles come from many suppliers."
>
> Where will margins be fat or thin? What would change your answer?

> [!check]- Answer & Why  
> **DriveCore holds the likely control point:** frames and repair shops are built around it, and switching means redesigning and retraining. Tires, brakes and saddles should be thin. VoltWay looks more like a PC maker than like Microsoft, because a logo does not make it hard to replace.
>
> **What would change it:** evidence that riders pay a premium for VoltWay specifically; a second drive system that fits the same frame and is supported by shops; or DriveCore facing strong substitutes among other bike makers' suppliers. Strong answers also note a missing fact: whether *other* bike brands depend on DriveCore. If only VoltWay does, DriveCore has power over VoltWay but not a control point across the market.

> [!question] 4. Spiral link  
> Concentrate makers typically earn much higher margins than bottlers, though bottlers handle the physical drink. Use layers and added value to explain why. Where does the PC comparison break down?

> [!check]- Answer & Why  
> Split the drink into concentrate and bottling. The concentrate maker owns the brand and formula that drinkers ask for, so its added value is large. A given bottler runs costly but more replaceable operations, and the brand owner decides who gets to bottle it, so the bottler's added value is smaller.
>
> **Where it differs:** the PC control points relied heavily on software compatibility and a network effect. A cola's hold comes mainly from brand, not from other layers being technically built around it. Similar margin pattern, different source.

---

### Retention Anchors

**Primitives**

- **Modular:** parts swap through agreed interfaces. **Integrated:** parts are designed around each other.
- **Layer commoditization:** many interchangeable suppliers, so margins get squeezed.
- **Control point:** others are built around it, *and* it is hard to swap.

**Causal chain**

- Open interface → more substitutes in a layer → price competition → thin margin
- Others built around a hard-to-swap layer → buyers cannot easily leave → fat margin

**Refuted**

- ~~The name on the box earns the most.~~ Keeping the money matters, not collecting it.
- ~~Opening a standard lifts all layers.~~ Volume can grow while one layer's margins collapse.
- ~~Excellent operations, an early start or a network effect guarantees safety.~~ Each needs a test of who can be swapped out, and where.

**One-line habit:** split the product, count the real substitutes in each layer, check who is built around whom, then name what would break it.
