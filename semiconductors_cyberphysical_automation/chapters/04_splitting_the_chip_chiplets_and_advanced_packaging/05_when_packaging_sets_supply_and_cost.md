## When packaging sets supply and cost

### Advance Organizer

In this chapter you split one chip into several pieces (**chiplets**) and joined them in a package. This unit asks two business questions about that package:

1. **What does one working part cost?**
2. **How many working parts can ship?**

Four earlier ideas do most of the work:

- **What a sellable chip costs:** wafer cost is shared among only the good dies, and one-time design and mask cost is shared among the units sold.
- **The scanner as a factory bottleneck:** a production line can go no faster than its slowest required step.
- **The toll on every bit:** moving data between separate pieces costs energy, and longer or less dense links cost more.
- **Heat and assembly losses:** every joining step can fail, and one failure can scrap a package full of good dies.

The examples use an **AI accelerator**, a chip package built to do the heavy arithmetic of artificial intelligence. All prices, quantities and yields in the examples are invented round numbers for practice.

> [!question] Entry Prediction  
> Each accelerator needs 1 processor die and 4 memory stacks. In one quarter a company can get:
>
> - good processor dies: 300,000
> - memory stacks: 800,000
> - assembly slots (packages the joining line can build): 125,000
>
> 80% of assembled packages work. The company buys 50% more processor wafers. **How many more working accelerators does it ship?** Write down a number before opening the answer.

> [!check]- Answer & Why  
> **None.** The assembly line can still build only 125,000 packages, and 80% of those is 100,000 working parts. The extra dies wait in storage. If you predicted 50% more, you treated the processor as the only input that matters.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Open up one accelerator

The **memory stacks** are several memory dies piled vertically. They sit beside the processor die on a **silicon interposer**, a slice of silicon carrying very fine wires. The interposer sits on a **package substrate**, the sturdier board that connects the package to the outside world.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 270" width="100%" role="img">  
<title>Package cross-section with cost lines (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="270" fill="`#ffffff`" />  
<rect x="60" y="180" width="520" height="34" fill="`#c8e6c9`" stroke="`#222222`" />  
<rect x="100" y="150" width="440" height="30" fill="`#cfd8dc`" stroke="`#222222`" />  
<rect x="240" y="95" width="160" height="55" fill="`#bbdefb`" stroke="`#222222`" />  
<g fill="`#ffe0b2`" stroke="`#222222`">  
<rect x="125" y="98" width="90" height="13" /><rect x="125" y="111" width="90" height="13" /><rect x="125" y="124" width="90" height="13" /><rect x="125" y="137" width="90" height="13" />  
<rect x="425" y="98" width="90" height="13" /><rect x="425" y="111" width="90" height="13" /><rect x="425" y="124" width="90" height="13" /><rect x="425" y="137" width="90" height="13" />  
</g>  
<g font-family="sans-serif" font-size="14" fill="`#111111`" text-anchor="middle">  
<text x="320" y="120">Processor die</text>  
<text x="320" y="138">USD 500</text>  
<text x="170" y="62">Memory stack</text>  
<text x="170" y="80">USD 200 each</text>  
<text x="470" y="62">4 stacks in all</text>  
<text x="470" y="80">(2 shown)</text>  
<text x="320" y="170">Interposer: USD 100</text>  
<text x="320" y="202">Package substrate: USD 60</text>  
<text x="320" y="242">Assembly (joining): USD 80</text>  
<text x="320" y="262">Final test of finished package: USD 60</text>  
</g>  
<g stroke="`#222222`">  
<line x1="170" y1="84" x2="170" y2="98" />  
<line x1="470" y1="84" x2="470" y2="98" />  
</g>  
</svg>

#### Worked Example 1: cost of one working part

The processor wafer costs $15,000. It holds 60 dies, and half are good. Assume failed packages are thrown away whole.

| Step | Calculation | Why this step |
| --- | --- | --- |
| 1. Good dies per wafer | $60 \times 0.5 = 30$ | Bad dies are never assembled |
| 2. Cost per good die | $15{,}000 \div 30 = \$500$ | Good dies carry the whole wafer bill |
| 3. Memory | $4 \times 200 = \$800$ | Every part uses four stacks |
| 4. All inputs for one attempt | $500+800+100+60+80+60 = \$1{,}600$ | Each attempt consumes all of these |
| 5. Cost per **working** part | $1{,}600 \div 0.8 = \$2{,}000$ | 10 attempts cost $16,000 but give only 8 parts |

This is the **total cost of a packaged part**. The memory costs more than the processor die, and assembly failures add $400 to every part you can sell.

If design and masks cost $300 million and you sell 1 million parts, add another $300, for $2,300 in all.

> [!question] Faded Example 1  
> A smaller accelerator uses a $12,000 wafer with 80 dies at 50\% yield, so each good die costs $300. It needs 2 memory stacks at $150 each, a $70 interposer, a $50 substrate, $50 of assembly and $30 of test. 80% of packages work.
>
> 1. What do the inputs for one attempt total?
> 2. What does one working part cost, before design and mask cost?
> 3. What does it cost if package yield rises to 90%?

> [!check]- Answer & Why
>
> 1. $300 + 300 + 70 + 50 + 50 + 30 = \$800$
> 2. $800 \div 0.8 = \$1{,}000$
> 3. $800 \div 0.9 \approx \$889$
>
> No input became cheaper in step 3. Fewer good dies and memory stacks were thrown away, so each working part carries less waste.

#### Step 2: Count what can ship

Cost asks what one part **uses up**. Supply asks which input **runs out first**. To compare inputs, convert each into the number of packages it could support.

```mermaid
flowchart LR
    W["Good processor dies<br/>300,000 packages' worth"] --> A["Assembly line<br/>125,000 slots<br/>(runs out first)"]
    M["Memory stacks<br/>800,000 / 4 = 200,000"] --> A
    I["Interposers<br/>240,000"] --> A
    S["Substrates<br/>250,000"] --> A
    A --> T["Final test<br/>can check 220,000"]
    T --> O["Working parts<br/>125,000 x 0.8 = 100,000"]
```

#### Worked Example 2: shipments in one quarter

1. **Convert to packages.** Divide each supply by the amount one package needs. Only memory changes: $800{,}000 \div 4 = 200{,}000$.
2. **Take the smallest.** The list is 300,000; 200,000; 240,000; 250,000; 125,000; 220,000. The smallest is 125,000, because no package can be finished while any required input or step is missing.
3. **Apply package yield.** $125{,}000 \times 0.8 = 100{,}000$ working parts.

This is **supply capped by the scarcest input**. The scarcest input is the **binding constraint**.

> [!question] Faded Example 2  
> The company doubles its assembly slots to 250,000. Everything else stays the same.
>
> 1. Which input now runs out first?
> 2. How many working parts ship?

> [!check]- Answer & Why
>
> 1. **Memory**, at 200,000 packages.
> 2. $200{,}000 \times 0.8 = 160{,}000$.
>
> Doubling assembly raised shipments by 60%, not 100%. Relieving one limit exposes the next one, so always recheck the whole list after an expansion.

#### Step 3: One chiplet, several products

**Chiplet reuse** means designing a die once and using it in several products. Suppose a company sells small, medium and large processors.

| Plan | One-time cost |
| --- | --- |
| Three separate single-die designs, $200 million each | $600 million |
| One chiplet design ($250 million), used 1, 2 or 4 times, plus three package designs ($20 million each) | $310 million |

Reuse saves $290 million up front. Now suppose the chiplet versions cost $20 more per part to make, averaged over the products sold.

$$
\text{Break-even volume} = \frac{290{,}000{,}000}{20} = 14{,}500{,}000 \text{ parts}
$$

- At 2 million parts, the extra making cost is $40 million, so reuse is still $250 million ahead.
- At 20 million parts, the extra making cost is $400 million, so separate designs are $110 million cheaper.

#### Step 4: The general rules

Cost of one working package, where $Y_{\text{pkg}}$ is the fraction of assembled packages that work:

$$
C_{\text{part}} = \frac{C_{\text{dies}} + C_{\text{memory}} + C_{\text{interposer}} + C_{\text{substrate}} + C_{\text{assembly}} + C_{\text{test}}}{Y_{\text{pkg}}}
$$

Then add design cost:

$$
C_{\text{sold}} = C_{\text{part}} + \frac{\text{one-time cost}}{\text{parts sold}}
$$

Supply, where $S$ is how much of an input you have, $n$ is how much one package needs, and $\min$ means "take the smallest":

$$
\text{Working parts} = Y_{\text{pkg}} \times \min\left(\frac{S_1}{n_1}, \frac{S_2}{n_2}, \dots\right)
$$

**In words: costs add up, but supply takes the smallest.**

### First-Principles Mechanism & Misconceptions

#### Why the two rules differ

Every finished package consumes **all** its inputs, so their costs add. A failed package loses them all, so you divide by package yield.

Inputs usually **cannot substitute** for one another. A spare processor die cannot do the job of a missing memory stack, so surplus in one place does not fill a shortage in another.

The simple rules need adjusting in these cases:

- **Stored stock** can let shipments exceed this quarter's production until the stock is gone.
- **Low demand** can be the real limit. Then more supply of anything sells nothing extra.
- **A second supplier or a partly working design** can loosen a limit, for example by selling a version with fewer memory stacks.
- **Shared lines** force a choice between products, because an assembly slot used for one is unavailable to another.

#### The 2023–24 accelerator shortage

The leading accelerators used **high-bandwidth memory** (stacked memory placed beside the processor) and TSMC's **CoWoS** packaging (chip-on-wafer-on-substrate, an interposer-based method).

In September 2023, TSMC's chairman said the problem was a shortage of CoWoS packaging capacity rather than of AI chips, with the company able to support about 80% of customer demand. The analyst firm SemiAnalysis also reported that Nvidia had no trouble getting additional wafer supply. [www.anandtech.com](https://at-web1.www.anandtech.com/show/20045/tsmc-short-supply-of-compute-gpus-to-persist-for-15-years)[newsletter.semianalysis.com](https://newsletter.semianalysis.com/p/ai-capacity-constraints-cowos-and)

Memory was tight too. By May 2024, the memory maker SK Hynix had sold out its high-bandwidth memory for 2024 and almost all of 2025. [Fortune](https://fortune.com/asia/2024/05/02/sk-hynix-ceo-sold-out-chips-2025-ai-boom/)

[Inference] Which input was tightest probably varied between buyers and over time. These statements do not give a complete count of every input.

Sources: [AnandTech on TSMC](https://at-web1.www.anandtech.com/show/20045/tsmc-short-supply-of-compute-gpus-to-persist-for-15-years), [SemiAnalysis](https://newsletter.semianalysis.com/p/ai-capacity-constraints-cowos-and), [Fortune on SK Hynix](https://fortune.com/asia/2024/05/02/sk-hynix-ceo-sold-out-chips-2025-ai-boom/)

#### Misconception 1: "Only leading-edge wafer fabs limit chip supply"

> [!question] Predict  
> A government pays for a new fab making the most advanced processor wafers. Accelerator assembly and memory output stay unchanged, and one of them is already the tightest limit. What happens to accelerator shipments?

> [!check]- Answer & Why  
> **Refute:** they do not rise. The new fab adds an input that was not scarce.
>
> **Repair:** wafer fabs *can* be the binding constraint, but you have to check. List every required input and step, convert each to packages, and take the smallest.

#### Misconception 2: "Chiplets are cheaper by definition"

> [!question] Predict  
> A 100 mm² chip is split into two chiplets of 55 mm² each. The extra 5 mm² on each holds the link between them. Do smaller dies make the product cheaper?

> [!check]- Answer & Why  
> **Refute:** not here. With 0.1 defects per cm², the single die already yields about 90%, so there is little waste to recover.
>
> - Single die: about $27.6 of silicon.
> - Two chiplets: about $28.2 of silicon, because of the added link area.
>
> Then the two-die package costs more to assemble and test, and fails more often.
>
> **Repair:** chiplets pay off only when their gains (better die yield, reuse, or exceeding the maximum printable die size) outweigh link area, packaging cost, assembly loss and link energy.

### Contrasting Cases

#### Large chip versus small chip

Both cases use a $16,000 wafer, 0.1 defects per cm², and the yield curve $Y = e^{-D \times A}$, where $D$ is defect density and $A$ is die area. Die prices include testing each die before assembly.

|  | Large, single | Large, split | Small, single | Small, split |
| --- | --- | --- | --- | --- |
| Die area | 800 mm² | 2 × 440 mm² | 100 mm² | 2 × 55 mm² |
| Dies per wafer | 64 | 128 | 640 | 1,200 |
| Die yield | 44.9% | 64.4% | 90.5% | 94.6% |
| Silicon per package | $557 | $388 | $27.6 | $28.2 |
| Packaging and final test | $80 | $150 | $8 | $20 |
| Package yield | 98% | 95% | 99% | 97% |
| **Cost per working part** | **$650** | **$566** | **$36** | **$50** |

The method is the same in all four columns. The large chip gains because splitting recovers a lot of wasted silicon. The small chip loses because there was little to recover.

#### Reuse versus a look-alike

| Situation | Is it reuse? | What follows |
| --- | --- | --- |
| One compute chiplet appears in three products | Yes | One design bill is spread over all three products' sales |
| One product is split into two different chiplets used nowhere else | **No** (non-example) | You pay to design two dies and gain no sharing across products |

The second case may still be worthwhile for yield or size reasons, but reuse cannot be its justification.

### Exit Check (Unassisted Production)

Work these without looking back.

> [!question] 1. Mechanism recall  
> Why do input costs add while input supplies do not? And why does 80% package yield raise cost per working part by 25% rather than 20%?

> [!check]- Answer & Why  
> Each package consumes every input, so you pay for all of them. Output stops when any one required input runs out, so the smallest supply sets the limit.
>
> For yield, $1 \div 0.8 = 1.25$. The bill for 10 attempts is shared among 8 working parts, not 10.

> [!question] 2. Discrimination  
> Use Worked Examples 1 and 2 ($2,000 per part; 100,000 shipped). Compare:
>
> - **A:** the processor die falls from $500 to $400.
> - **B:** package yield rises from 80% to 90%.
>
> What does each do to cost and to shipments?

> [!check]- Answer & Why
>
| Change | Cost per working part | Shipments |
| --- | --- | --- |
| A | $1{,}500 \div 0.8 = \$1{,}875$ | 100,000 (unchanged) |
| B | $1{,}600 \div 0.9 \approx \$1{,}778$ | $125{,}000 \times 0.9 = 112{,}500$ |
>
> A cheaper die does not create an assembly slot. Higher package yield gets more working parts from the same scarce slots, so it improves both.

> [!question] 3. Novel transfer  
> A pitch says: "We have reserved 500,000 good chiplets per quarter, and each product uses 2, so we will ship 250,000 products."
>
> Each product also needs 6 memory stacks, and 720,000 stacks are available. Assembly can build 200,000 packages. Package yield is 90%. Inputs per attempt are: chiplets $100 each, memory $100 per stack, interposer $90, substrate $40, assembly $50, test $20.
>
> Find the cost per working part and the realistic shipments. Should new money go to wafers, assembly or memory?

> [!check]- Answer & Why  
> **Cost:** $200 + 600 + 90 + 40 + 50 + 20 = \$1{,}000$ per attempt, so $1{,}000 \div 0.9 \approx \$1{,}111$ per working part, before design cost.
>
> **Supply:** chiplets support 250,000 packages, memory 120,000, assembly 200,000. Memory binds, so shipments are $120{,}000 \times 0.9 = 108{,}000$.
>
> **Investment:** memory first. With enough of it (at least 1.2 million stacks), assembly becomes the limit at 180,000 working parts. Reaching 250,000 shipments would need more assembly capacity, memory *and* chiplets, because failed packages consume inputs too.
>
> The pitch counted only one input and ignored package yield.

> [!question] 4. Spiral link  
> A second scanner lets a processor wafer factory produce 40% more wafers, yet the company ships no more accelerators. Explain using the scanner bottleneck idea. Then say where "cost per good die" enters this unit's cost sum.

> [!check]- Answer & Why  
> The scanner may have been the slowest step **inside the wafer factory**, but the accelerator supply chain also includes memory and assembly. The same bottleneck rule applies to the larger chain, and its slowest part lies elsewhere.
>
> Cost per good die supplies the $C_{\text{dies}}$ term. It is only one term in the packaged cost, and it is then affected by package yield too.

### Retention Anchors

**Primitives**

- **Total cost of a packaged part:** add everything one attempt uses, divide by package yield, then add the share of one-time cost.
- **Chiplet reuse:** one die design serves several products and shares its design bill.
- **Scarcest input:** convert every supply to packages, take the smallest, then apply package yield.

**Causal edges**

- Package fails → all its parts are lost → cost per working part rises.
- Binding constraint expands → shipments rise → the next constraint appears.
- Smaller dies → less defect waste, but more link area and assembly work.
- Reuse → lower one-time cost, which must be weighed against any extra cost per part.

**Refuted**

- "Only leading-edge wafer fabs limit supply." Memory, packaging, substrates, test or demand can limit it.
- "Chiplets are cheaper by definition." They are cheaper only when the gains exceed the added costs.

**Next:** you will choose a package for a product on your own, using both the cost sum and the supply list.
