## One big die or four small ones?

*Chapter 4 of 9, Splitting the Chip · Unit 27 of 57*

### Advance Organizer

**Where you are.** You know that larger dies are bigger targets for killer defects (*A wafer full of dead chips*), and you built the yield curve by treating a die as many tiny squares that must all survive (*Building the yield curve from tiny squares*). This unit asks what happens when you cut the design apart.

**Two refreshers.**

- **What a sellable chip costs:** the money spent on a wafer is carried by the good dies only, so low yield makes each good die expensive.
- **Printing a chip layer by layer:** a machine projects the pattern on a mask onto one rectangle of the wafer, moves, and repeats.

**The problem this solves.** A roadmap says, "We moved to small chiplets, so yield and cost are solved." You will be able to check that claim with a few lines of arithmetic.

**Two words first.** A **die** is one rectangle of circuitry cut from a wafer. A **package** is the protective case that holds the silicon and connects it to the circuit board.

> [!question] Entry Prediction  
> A design needs 600 mm² of silicon. As one die, about 55% come out working. Cut into four 150 mm² dies, about 86% of the small dies work.
>
> A factory takes four small dies straight from the wafer, **without testing them**, and joins them into one product. A product works only if all four work. About what fraction of products work?
>
> (a) 86% (b) 55% (c) somewhere in between
>
> Write down your choice and one reason.

> [!check]- Answer & Why  
> **(b), about 55%.** All four must work, and independent chances multiply: $0.86 \times 0.86 \times 0.86 \times 0.86 \approx 0.55$. Cutting the design apart did not remove any defects or make any circuitry safer. If you chose (a), you used the chance for *one* small die as the chance for *four*.

### Concrete-to-Abstract Model

#### One defect, two designs

Picture the same killer defect landing on the same spot in two designs.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 300" width="100%" role="img" aria-label="One defect scraps a whole large die, but only one quarter of a four-piece design">  
<title>One defect, two designs (svg_diagram)</title>  
<text x="160" y="28" text-anchor="middle" font-size="16" fill="currentColor">One big die (svg_diagram)</text>  
<rect x="60" y="45" width="200" height="200" fill="`#d9534f`" fill-opacity="0.35" stroke="currentColor" stroke-width="2" />  
<path d="M95 80 L115 100 M115 80 L95 100" stroke="currentColor" stroke-width="4" />  
<text x="160" y="275" text-anchor="middle" font-size="15" fill="currentColor">600 mm² scrapped</text>  
<text x="480" y="28" text-anchor="middle" font-size="16" fill="currentColor">Four small dies</text>  
<rect x="380" y="45" width="96" height="96" fill="`#d9534f`" fill-opacity="0.35" stroke="currentColor" stroke-width="2" />  
<rect x="484" y="45" width="96" height="96" fill="`#5cb85c`" fill-opacity="0.35" stroke="currentColor" stroke-width="2" />  
<rect x="380" y="149" width="96" height="96" fill="`#5cb85c`" fill-opacity="0.35" stroke="currentColor" stroke-width="2" />  
<rect x="484" y="149" width="96" height="96" fill="`#5cb85c`" fill-opacity="0.35" stroke="currentColor" stroke-width="2" />  
<path d="M415 80 L435 100 M435 80 L415 100" stroke="currentColor" stroke-width="4" />  
<text x="480" y="275" text-anchor="middle" font-size="15" fill="currentColor">150 mm² scrapped</text>  
</svg>

- A **single-die design** puts all the circuitry on one die.
- A **chiplet design** divides the circuitry among several smaller dies, called **chiplets**, and joins them inside one package.

In the picture, the chiplet design loses less silicon to the same defect. But you only get that benefit if you **find the bad quarter before joining**.

#### Why cutting alone changes nothing

Go back to the tiny squares. The big die survives only if every tiny square survives. Four untested quarters contain the same squares, grouped into four sets, and every square must still survive.

With die area $A$ and defect density $D$, die yield is $Y = e^{-AD}$. For four quarters that must all work:

$$
\left(e^{-AD/4}\right)^4 = e^{-AD}
$$

That is exactly the yield of the big die.

#### What changes the result: test first

Tiny metal needles can touch contact points on each die and run electrical checks before anything is joined. A die that passes is called a **known good die**. Testing removes no defects. It lets you **throw away one bad piece instead of the three good pieces attached to it**.

```mermaid
flowchart LR
    A["Wafer of small dies"] --> B{"Test each die"}
    B -->|Fails| C["Discard that die only"]
    B -->|Passes| D["Stock of known good dies"]
    D --> E["Join any four"]
    E --> F["One product"]
```

"Known good" means "passed the tests we ran." A test can miss a fault, so it is not a guarantee.

#### The price of cutting: link circuits

Circuits that were neighbors on one die now sit on separate pieces. Each chiplet needs **link circuits** near its edge to send signals to the others and receive them. These take up extra silicon, which the single die did not need.

#### The invariant

To compare designs, ask: **how much silicon must be made for each working product?**

| Design | Silicon made per working product |
| --- | --- |
| Single die | die area ÷ die yield |
| Chiplets, **tested** first | (number × chiplet area) ÷ yield of **one** chiplet |
| Chiplets, **untested** | (number × chiplet area) ÷ (yield of one chiplet)$^{\text{number}}$ |

Chiplet area **includes** the link circuits. This count treats silicon cost as proportional to area and ignores edge loss. It also assumes testing and joining are free, and that joining never fails.

#### A ceiling: some dies are too big to print

The printing machine can project only a limited rectangle in one exposure. The largest die that fits in that rectangle is set by the **reticle limit** ("reticle" is another word for the mask).

| Printing tool | Largest rectangle on the wafer | Area |
| --- | --- | --- |
| Standard deep and extreme ultraviolet | 26 mm × 33 mm | 858 mm² |
| Higher-NA extreme ultraviolet (NA 0.55) | 26 mm × 16.5 mm | 429 mm² |

**Both side lengths must fit, not just the area.** A design bigger than the limit cannot be printed the ordinary way as one die, whatever its yield would be. There are specialized exceptions that add wiring between neighboring printed rectangles and use spare circuits to survive defects, such as the wafer-sized processors made by Cerebras.

### Worked → Faded Practice + Misconception Repair

#### Worked example

**Given:** 600 mm² of circuitry and $D = 0.1$ defects per cm². The alternative is four chiplets, each needing 10% extra area for links (an illustrative figure).

**Step 1. Check that it can be printed.** 600 mm² could be 24 mm × 25 mm, which fits in 26 × 33. *Why first:* if the single die cannot be printed, it is not a real option.

**Step 2. Find the single-die yield.** 600 mm² = 6 cm², so $Y = e^{-6 \times 0.1} = e^{-0.6} \approx 0.549$. *Why convert:* $A$ and $D$ must use the same area unit.

**Step 3. Find the single-die silicon.** $600 \div 0.549 \approx 1093$ mm². *Why divide:* the good dies must carry the silicon spent on the bad ones.

**Step 4. Size one chiplet.** $150 \times 1.10 = 165$ mm² = 1.65 cm². *Why add first:* link circuits can be hit by defects too.

**Step 5. Find the chiplet yield.** $e^{-0.165} \approx 0.848$.

**Step 6. Find the silicon with testing.** $(4 \times 165) \div 0.848 \approx 778$ mm². *Why no fourth power:* bad chiplets were removed before joining. Yield tells you how many to **make**.

**Step 7. Compare, including the untested case.** Untested silicon is $660 \div 0.848^4 \approx 1277$ mm².

| Design | Silicon per working product |
| --- | --- |
| Single die | 1093 mm² |
| Four chiplets, tested | **778 mm²** (about 29% less) |
| Four chiplets, untested | 1277 mm² (about 17% more) |

**Conclusion:** the saving comes from splitting **and** testing. Splitting without testing pays for link silicon and gets nothing back.

#### Your turn (faded)

> [!question] Finish the comparison  
> A 400 mm² design, with $D = 0.2$ per cm², could be split into **two** chiplets with 10% extra area each.
>
> Already done for you:
>
> - Single die: yield $e^{-0.8} \approx 0.449$, so silicon is about 890 mm².
> - Each chiplet: $200 \times 1.10 = 220$ mm².
>
> You finish, using $e^{-0.44} \approx 0.644$:
>
> 1. What is $A \times D$ for one chiplet?
> 2. How much silicon per working product, **with** testing?
> 3. How much **without** testing?

> [!check]- Answer & Why
>
> 1. $2.2 \text{ cm}^2 \times 0.2 = 0.44$.
> 2. $440 \div 0.644 \approx 683$ mm², about 23% less than 890. You divide by the yield of **one** chiplet because each failed piece is discarded alone.
> 3. $440 \div 0.644^2 \approx 1061$ mm², worse than the single die. Both untested pieces must happen to be good, and you have also paid for the links.

#### Misconception 1: "Four 80%-good chiplets make an 80%-good product"

Untested, the product chance is $0.8^4 \approx 0.41$. Fewer than half work.

With testing, the 80% means something different: on average you must **make** 5 chiplets to get 4 that pass. It describes how much silicon you consume. It is not the chance that the finished product works, which also depends on what the test misses and on the joining step.

#### Misconception 2: "Splitting a chip always lowers its cost"

Take a small 80 mm² die with $D = 0.1$. It already yields about 92%, so it needs about **87 mm²** of silicon per good die. Cut it into four 20 mm² pieces, each needing 4 mm² of links. The 24 mm² pieces yield about 98%, but you need about **98 mm²** per product. That is **13% more**, even with testing.

The same pattern appears across sizes (four tested chiplets, 10% link silicon, $D = 0.1$):

| Circuitry | Single die | Four chiplets | Less silicon |
| --- | --- | --- | --- |
| 100 mm² | 111 mm² | 113 mm² | Single die, narrowly |
| 200 mm² | 244 mm² | 232 mm² | Chiplets, narrowly |
| 400 mm² | 597 mm² | 491 mm² | Chiplets |
| 800 mm² | 1780 mm² | 1097 mm² | Chiplets, by a lot |

**Splitting pays when the silicon saved from defects exceeds what you add.** The additions include link silicon, testing each die, joining, and the one-time design work for the split. A large die and a high defect density favor splitting.

The saving can also be smaller than this simple curve suggests:

- **Spare circuits and binning** may let you sell a large die that has a defect.
- **Clustered defects** pile several hits onto one area, so large dies often yield better than $e^{-AD}$ predicts.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> A colleague says, "Small dies yield better than big ones, so cutting our chip into four automatically means more working products per wafer." In three or four sentences, say what is right, what is missing, and why.

> [!check]- Answer & Why  
> A strong answer has these links:
>
> - **Right:** each small die is a smaller target, so it is more likely to be good.
> - **Missing:** a product needs all four. Without testing, multiplying the four chances gives back the big-die yield, and link silicon makes it worse.
> - **Cause of the gain:** testing before joining means a defect scraps one small piece rather than the whole design.
> - **Condition:** the silicon saved must exceed the added links and other costs.

> [!question] 2. Audit an unseen pitch  
> "Our processor needs 1,000 mm² of circuitry. We will use two 500 mm² chiplets. Each yields about 61%, so our product yields 61%. The single-die version would yield only 37%."
>
> Use $D = 0.1$ per cm², 10% extra area for links, and $e^{-0.55} \approx 0.577$.
>
> 1. What is wrong with the single-die comparison?
> 2. What must be true for the chiplet yield claim to be useful?
> 3. How much silicon is needed per working product?
> 4. Can the chiplets be printed on a standard tool? On the higher-NA tool?

> [!check]- Answer & Why
>
> 1. **The baseline cannot be built the ordinary way.** 1,000 mm² exceeds 858 mm², so 37% describes a die that could not be printed in one exposure. The real reason to split here is first of all the size limit.
> 2. **The chiplets must be tested first.** Untested, both must be good: $0.577^2 \approx 33\%$. Even then, 61% is not the finished product's yield. The pitch also left out link silicon, which lowers each chiplet's yield to about 58%.
> 3. Each chiplet is 550 mm². With testing, $1100 \div 0.577 \approx 1906$ mm².
> 4. **Standard:** yes, for a suitable shape such as 22 mm × 25 mm. **Higher-NA:** no, because 550 mm² exceeds 429 mm². Three chiplets of about 367 mm² each (for example 23 mm × 16 mm) could fit, assuming the same 10% link overhead still holds.

> [!question] 3. Quick check on shape  
> A die is planned at 35 mm × 20 mm. Its area, 700 mm², is below 858 mm². Can a standard tool print it in one exposure?

> [!check]- Answer & Why  
> **No.** The 35 mm side is longer than the 33 mm limit, and turning the die does not help. The printable region is a rectangle, so each side must fit, not just the total area.

### Retention Anchors

**Core primitives**

- **Single die versus chiplets:** one large piece, or several smaller pieces joined in one package.
- **Known good die:** a die that passed testing before being joined.
- **Reticle limit:** the largest rectangle printable in one exposure, commonly 26 mm × 33 mm.

**Causal chain**

- Smaller die → smaller defect target → higher yield **per die**.
- Test before joining → a bad die is discarded alone → less silicon per working product.
- Split the design → add link circuits → some of the saving is used up.

**Boundary conditions**

- No testing means no yield gain from splitting.
- A small or already high-yield die may cost more when split.
- A design that exceeds the reticle limit in area or in either side needs splitting or a specialized technique.

**One question to ask of any chiplet claim:** "Tested when, how much extra silicon for links, and compared with what die that could actually be built?"
