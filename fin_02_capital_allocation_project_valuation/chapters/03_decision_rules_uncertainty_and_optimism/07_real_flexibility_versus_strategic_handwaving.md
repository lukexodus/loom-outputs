## Real Flexibility Versus Strategic Hand-Waving

### Advance Organizer

**Where you are:** Chapter 3, on decision rules, uncertainty and optimism.

**Refresher:** Sensitivity, break-even and scenarios show how value moves when inputs change, and where it reaches zero.

**The gap:** So far, each scenario has assumed that you follow the same plan whatever happens. Real managers can sometimes wait, see a result, and then change the plan.

**The problem this solves:** A business case shows a negative value, then says "but it is strategic." You need to tell whether that sentence points to a later choice that is worth money, or to nothing you can check.

Three terms before we start:

| Term | Plain meaning |
| --- | --- |
| **Staged investment** | Paying in steps, where each later payment is decided after seeing an earlier result |
| **Option to expand or abandon** | A *right, but not a duty*, to do more later, or to stop and recover something |
| **Decision tree** | A diagram of your choices and of the outcomes that chance decides, in time order |

> [!question] Entry Prediction  
> A food company can run a small pilot plant. Taken alone, the pilot destroys value. Which of these could make funding it the right decision?
>
> A. The board labels the pilot "strategic."  
> B. The company promises today to build the full plant next year.  
> C. The company can decide next year whether to build, after seeing pilot sales.
>
> Commit to one answer and give the causal reason.

> [!check]- Answer & Why  
> **C can do it, though it is not guaranteed to.** The later choice lets the company take the good outcome and refuse the bad one. A label changes no cash flow. A promise (B) locks the company into the bad outcome as well as the good one. Whether C is *enough* depends on the numbers.

### Concrete-to-Abstract Model

#### Concrete: the frozen-meals pilot

All amounts are in millions of dollars. The required return is 10% a year.

- **Today:** the pilot costs $12. It returns $4.4 at the end of year 1.
- **End of year 1:** demand is revealed. The company *may* build a full plant for $50.
- **Strong demand (40% chance):** the plant's later cash flows are worth $83 at that date.
- **Weak demand (60% chance):** they are worth only $17.

On its own, the pilot is worth $-12 + 4.4/1.1 = -8$.

#### Representational: the tree

Rectangles are **your choices**. The circle is **chance**.

```mermaid
flowchart LR
    A["TODAY: run pilot?<br/>cost 12, returns 4.4 in year 1"] -->|run it| B(("END OF YEAR 1<br/>demand revealed"))
    A -->|do not run| Z["value 0"]
    B -->|"strong 40%, plant worth 83"| C["Build for 50?"]
    B -->|"weak 60%, plant worth 17"| D["Build for 50?"]
    C -->|"build ✔"| E["+33"]
    C -->|stop| F["0"]
    D -->|build| G["-33"]
    D -->|"stop ✔"| H["0"]
```

#### Valuing the tree: work from right to left

1. **At each later choice, take the better action.** Strong: build, $83-50=+33$. Weak: stop, $0$ beats $-33$. *Why first?* You will know the demand result when you choose.
2. **At the chance circle, weight by probability.** $0.4(33)+0.6(0)=13.2$. This is the scenario-weighted outcome you already know.
3. **Discount to today.** $13.2/1.1=12$.
4. **Add the first stage.** $-8+12=+4$.

Now compare three plans:

| Plan | What happens at year 1 | Value today |
| --- | --- | --- |
| Pilot only | No plant is possible | $-8$ |
| Commit today to pilot and plant | Build in both outcomes | $-14$ |
| Pilot, then decide | Build only if demand is strong | $+4$ |

The right to expand adds $4-(-8)=12$ compared with having only the pilot. This is a with-versus-without comparison.

The committed plan is worse because it includes the loss in the weak branch: $-8+\frac{0.4(33)+0.6(-33)}{1.1}=-14$.

#### Abstract: the invariant

**Choose inside each outcome first, then average.** For an option to expand:

$$
\text{Value today}=\text{Stage 1 value}+\frac{p\,\max(S_{\text{strong}}-K,\,0)+(1-p)\,\max(S_{\text{weak}}-K,\,0)}{1+r}
$$

Here $p$ is the chance of the strong outcome, $S$ is what the later project is worth at year 1, $K$ is what it costs, and $r$ is the required return.

If you average first, you get $0.4(83)+0.6(17)-50=-6.6$ at year 1, and you miss that you can build in one outcome and refuse in the other.

**Two cautions.** The answer of $+4$ is only as good as the 40%. The pilot breaks even when $-8+p(33/1.1)=0$, so $p\approx26.7\%$. Also, using the same 10% for the later choice is a simplification, because an option's risk usually differs from the base project's. Treat the result as approximate.

#### The test for a "strategic" claim

| Ask | A real choice says | Hand-waving says |
| --- | --- | --- |
| **Trigger:** what observed result makes us act? | "Monthly pilot sales reach a stated level" | "If the market develops" |
| **Cost:** what do we pay to get the choice, and to use it? | "12 now, 50 later" | "Modest upfront spend" |
| **Decision:** what can we do or refuse, and by when? | "Build or stop at year 1" | "Creates optionality" |
| **Payoff:** what is each branch worth? | "83 or 17" | "Significant upside" |
| **Dependence:** would we have this choice without today's spend? | "Only the pilot gives us the permit" | "Positions us" (we could enter later anyway) |

The trigger should be set where acting starts to add value: here, where the plant is worth at least its $50 cost.

### Worked -> Faded Practice + Misconception Repair

#### Worked example: the option to abandon

A production line costs $42 today. At the end of year 1:

- **Strong (50%):** continuing is worth $66.
- **Weak (50%):** continuing is worth $22, but the equipment could be sold for $33 after tax.

**Step 1: value the rigid plan.** *Why: you need the "without" case.*

$$
-42+\frac{0.5(66)+0.5(22)}{1.1}=-2
$$

**Step 2: choose inside each outcome.** *Why: the $42 is sunk by year 1, so it cannot affect this choice.*

- Strong: continue, because $66>33$.
- Weak: sell, because $33>22$. The sale price is what you give up by continuing.

**Step 3: average and discount.** *Why: today you do not know which outcome will occur.*

$$
-42+\frac{0.5(66)+0.5(33)}{1.1}=+3
$$

**Step 4: isolate the option.** The right to abandon is worth $3-(-2)=5$.

**Step 5: stress the load-bearing assumption.** *Why: a resale price is a forecast too.* Setting the value to zero gives a minimum sale price of $26.4. If the line is so specialised that buyers would pay less than that, the case fails. If a contract forbids stopping, there is no option at all.

#### Faded practice: staged investment

A company can pay $5 today for an engineering study that has no cash flows of its own. After one year:

- **Good result (30%):** investing $40 buys a project worth $62.
- **Bad result (70%):** investing $40 buys a project worth $18.

The project cannot be built without the study.

> [!question] Complete the tree  
> Step 1 is done: the first-stage value is $-5$.
>
> 2. What do you do after each result?
> 3. What is the value today?
> 4. What would the value be if you committed now to investing in both outcomes?
> 5. Past studies of this kind came back good only 20% of the time. Does your decision change?

> [!check]- Answer & Why  
> **2.** Good: invest, $62-40=+22$. Bad: stop, because $0$ beats $18-40=-22$.
>
> **3.** $-5+\frac{0.3(22)+0.7(0)}{1.1}=-5+6=+1$. The study is worth buying because it lets you avoid the larger bad investment.
>
> **4.** $-5+\frac{0.3(22)+0.7(-22)}{1.1}=-5-8=-13$. Without the right to stop, the study protects nothing.
>
> **5.** Yes. $-5+\frac{0.2(22)}{1.1}=-1$. The break-even chance is 25%. The outside view (how similar past projects turned out) puts you below it, unless there is specific evidence that this study differs.

#### Misconception repair: "It is negative, but it is strategic"

**The claim is wrong:** calling a project strategic does not justify a negative value.

**Why it tempts:** some projects really do open valuable later choices, so the word sounds as if the work has been done.

**Why it fails:** "strategic" adds no cash flow, trigger or decision. Suppose a buyer pays $300 for a company worth $220 on its own, with named synergies (extra value from combining) worth $50. The gap is still $220+50-300=-30$. Calling the company a "platform" leaves it at $-30$.

**What to do instead:**

| What sits behind the word | Treatment |
| --- | --- |
| A benefit to existing business, such as more sales of another product | Estimate it as an incremental spillover cash flow |
| A later choice that passes the test above | Value it with a tree |
| No trigger, cost or decision | Count no value for it until these are named |

A real option can also be **too small**. If it is worth $10 against a $30 gap, the deal still destroys $20.

### Exit Check (Production & Transfer)

> [!question] 1. Explain the cause  
> Without using the word "strategic," explain why the right to decide later can add value. Then give one situation where waiting for a result adds nothing.

> [!check]- Answer & Why  
> Deciding after a result lets you act in outcomes where acting adds value and refuse in outcomes where it destroys value. The gain comes from avoiding or limiting bad branches while keeping good ones.
>
> It adds nothing if the decision would be the same in every outcome, or if you cannot act on the result (for example, a contract already requires you to build).

> [!question] 2. New case: a toll road bid  
> A firm is bidding for a concession contract to run a toll road. The base bid is worth $-30$ (millions of dollars). The required return is 10%.
>
> The contract lets the firm, but does not require it, to build an extension for $150 at the end of year 2 if daily traffic passes a stated level.
>
> - High traffic (40%): the extension is worth $210.5 at that date.
> - Low traffic (60%): it is worth $110.
>
> The bid memo also says: "Winning positions us for the region's future partnership projects. And if traffic collapses, we can hand the road back."
>
> (a) Value the bid with the extension right. (b) How should you treat the "positions us" claim? (c) What must you check about handing the road back, and where could the loss go?

> [!check]- Answer & Why  
> **(a)** High: build, $210.5-150=60.5$. Low: do not build, value 0.
>
> $$
> -30+\frac{0.4(60.5)}{1.1^2}=-30+20=-10
> $$
>
> The option is real, but too small to cover the gap. It is discounted over two years because the payoff is measured at the end of year 2. With these payoffs, the chance of high traffic would need to reach 60% to break even.
>
> **(b)** Count nothing yet. It names no trigger, cost or decision, and it does not show that losing this bid would shut the firm out. To rescue the bid, a defined later choice would need to add at least $10 in today's money.
>
> **(c)** Check whether the contract actually permits exit, what triggers it, and what penalties or lost payments follow. If exit is allowed, value it as an option to abandon. The loss the firm avoids does not disappear: it may fall on lenders, the government or taxpayers, including through a public rescue. A concession contract therefore does not by itself move all traffic risk away from the public side.

### Retention Anchors

**Core primitives**

- **Staged investment:** pay a little, observe, then decide on the next payment.
- **Option:** a right to expand or abandon, with no duty to do it.
- **Tree valuation:** work right to left; choose, weight, discount, then add earlier cash flows.

**Causal edges**

- New information **plus** freedom to act on it → bad branches can be refused → value can rise.
- Commitment made in advance → bad branches stay in → the flexibility is lost.
- No trigger, cost or decision → nothing to value.

**Boundary conditions**

- A later choice has value only if the result can change what you do.
- Credit the option to today's spend only if that spend creates or improves the choice.
- A real option can still be too small to rescue a project.
- Probabilities, payoffs and resale values are assumptions. A precise-looking tree is not necessarily an accurate one.
