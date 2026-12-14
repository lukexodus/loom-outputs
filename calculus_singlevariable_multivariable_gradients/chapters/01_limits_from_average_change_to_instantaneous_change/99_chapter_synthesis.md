## Chapter 1 Synthesis: Limits: from average change to instantaneous change

**The chapter in one breath:** An average rate over a shrinking window can *settle* toward a number. Algebra computes that number, the $\varepsilon$–$\delta$ game proves the settling is real, the limit laws let us build big limits from small ones, and continuity asks when the number approached is also the number taken.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Average rate over shrinking window h<br/>(secant slope)"] --> B["Plug in h = 0 gives 0/0<br/>Signal: simplify first"]
    B --> C["Algebra toolkit<br/>substitute, factor, conjugate, common denominator"]
    C --> D["Settled value = the LIMIT"]
    D --> E["Epsilon-delta game<br/>PROVES the settling<br/>(tests a proposed limit)"]
    E --> F["Limit laws<br/>split the epsilon budget among pieces"]
    F --> C
    D --> G["One-sided limits<br/>left vs right"]
    G --> H["Two-sided limit exists<br/>only if both sides exist and agree"]
    F --> I["Limits at infinity<br/>divide by highest power of n"]
    H --> J["Continuity<br/>limit = value at the point"]
    D --> J
    J --> K["Three breaks<br/>removable, jump, infinite"]
    J --> L["Next chapter: derivative<br/>limit of secant slopes"]
    A -.->|"same recipe: nudge one input, hold others"| M["Preview: gradient<br/>one settled rate per input"]
```

**How to read it:** Follow the arrows downward. The loop between algebra and the limit laws is deliberate: the laws justify the algebra, and the algebra gives the laws something to compute. The dashed arrow is the chapter's long-range payoff, because every later "rate of change" is a limit of this kind.

### Side-by-Side Discrimination Table

| Confusable pair | Use **A** when… | Use **B** when… | Typical failure mode |
| --- | --- | --- | --- |
| **Limit** vs **value** $f(a)$ | You ask what outputs *approach* as $x\to a$ (ignores $x=a$ itself). | You ask what the function *does at* $x=a$. | Assuming they are equal. They match only if the function is continuous there. |
| **Average rate** vs **instantaneous rate** | You have two distinct times: $\dfrac{s(t+h)-s(t)}{h}$, a secant slope. | You want the speed *at one moment*: the limit of the averages as $h$ shrinks. | Calling instantaneous speed "undefined" because no time passes. Only the zero-length average is $0/0$. |
| **Direct substitution** vs **simplify first** | Plugging in gives a number over a *nonzero* denominator. | Plugging in gives $\frac00$. Pick the tool by shape. | Treating $\frac00$ as "does not exist" or as "the answer." It means "not finished." |
| **Factor-and-cancel** vs **conjugate** vs **common denominator** | Polynomial over polynomial → factor. | Square root present → multiply by the conjugate. A fraction inside a fraction → common denominator. | Cancelling *terms* (e.g. $x^2$ against $x$ in $\frac{x^2-4}{x-2}$) instead of *factors*. |
| **$\frac00$** vs **nonzero$/0$** | Top and bottom both head to $0$: a common factor may be hiding. | Top heads to a nonzero number, bottom to $0$: outputs blow up. | Hunting for a cancellation that cannot exist, instead of concluding there is no finite limit. |
| **Table of values** vs **proof** | Quick *guess* or a *check* of your algebra. | Cancelling a common factor, or an $\varepsilon$–$\delta$ argument, *proves* the settling. | Trusting a table alone. Tables suggest but never prove. |
| **Finding** a limit vs **testing** one | Algebra, laws, tables: *find* the candidate. | $\varepsilon$–$\delta$: *test* a proposed value against every tolerance. | Expecting the definition to produce the number, or passing a few tolerances and stopping. |
| **Two-sided** vs **one-sided** limit | The function behaves the same from both directions. | Formulas change at the point (piecewise, $\lvert x\rvert/x$). Compute left and right separately. | Assuming a two-sided limit exists when left and right disagree. |
| **Limit at a point** vs **limit at infinity** | $x\to a$: judged by $0<\lvert x-a\rvert<\delta$. | $n\to\infty$: judged by "beyond a cutoff $N$." Divide by the highest power. | Treating $\infty$ as a number and writing "$\infty/\infty=1$." |
| **Removable** vs **jump** vs **infinite** break | Finite limit but wrong or missing value → *repairable*. | Finite one-sided limits that disagree → jump. Unbounded outputs → infinite. Neither can be repaired. | "Limit exists ⇒ continuous." Counterexample: $f(3)=5$ while the limit is $6$. |

**Quick decision path:** Plug in. If you get a number, done. If $\frac00$, simplify by shape. If nonzero$/0$, stop: no finite limit. If the formula changes at the point, go one-sided. To finish, compare the limit with $f(a)$.

### Interleaved Practice Set

> [!question] **Problem 1: Choose the tool**  
> For each limit, name the right first move, then find the limit or say why none exists.  
> (a) $\displaystyle\lim_{x\to 2}\frac{x^2+1}{x+3}$  
> (b) $\displaystyle\lim_{x\to 0}\frac{\sqrt{x+4}-2}{x}$  
> (c) $\displaystyle\lim_{x\to 1}\frac{1}{x-1}$

> [!check]- Answer & Why  
> **(a)** Plug in first: $\frac{4+1}{2+3}=\frac55=1$. The denominator is nonzero, so we are done. (No algebra is needed.)  
> **(b)** Plugging in gives $\frac{2-2}{0}=\frac00$, and a square root is present, so use the conjugate. Multiplying top and bottom by $\sqrt{x+4}+2$ (the same nonzero quantity, so nothing changes) gives
>
> $$
> \frac{(x+4)-4}{x(\sqrt{x+4}+2)}=\frac{x}{x(\sqrt{x+4}+2)}=\frac{1}{\sqrt{x+4}+2}.
> $$
>
> Cancelling the *factor* $x$ is legal because the limit ignores $x=0$. Now substitution works: $\frac{1}{2+2}=\frac14$.  
> **(c)** Plugging in gives $\frac10$, which is nonzero over $0$. There is no cancellation to find. From the left the outputs are huge negatives, and from the right they are huge positives. So there is no finite limit (and the two sides disagree anyway).  
> **Why this works:** the shape of the expression chooses the tool, and $\frac00$ and $\frac{\text{nonzero}}{0}$ call for completely different responses.

> [!question] **Problem 2: Limit, continuity, and a tolerance**  
> Define $g(x)=\dfrac{x^2-9}{x-3}$ for $x\neq 3$, and $g(3)=5$.  
> (a) Find $\lim_{x\to 3} g(x)$.  
> (b) Is $g$ continuous at $3$? If not, name the break and say how to repair it.  
> (c) After your repair, the allowed output error is $\varepsilon=0.1$. What input closeness $\delta$ works?

> [!check]- Answer & Why  
> **(a)** For $x\ne3$, factor: $\dfrac{(x-3)(x+3)}{x-3}=x+3$. The limit ignores $x=3$ itself, so $\lim_{x\to3}g(x)=6$.  
> **(b)** Not continuous. Condition 3 fails: the limit is $6$ but $g(3)=5$. It is a **removable** break: the limit is finite, only the value is wrong. Repair it by redefining $g(3)=6$.  
> **(c)** After the repair, $g(x)=x+3$ everywhere, a line of slope $1$. Then $\lvert g(x)-6\rvert=\lvert x-3\rvert$, so $\delta=\varepsilon/1=0.1$ works. Any smaller $\delta$ also works.  
> **Why this works:** the limit exists even though the value is wrong, which is exactly why continuity needs its own third condition. And a slope of $1$ means the output error equals the input error, so $\delta=\varepsilon/\lvert m\rvert=\varepsilon$.

> [!question] **Problem 3: A piecewise function and a table that lies by omission**  
> Let $f(x)=\begin{cases}x^2+1 & x<2\quad  kx-1 & x\ge 2\end{cases}$.  
> (a) Find the left-hand limit at $x=2$.  
> (b) Find the value of $k$ that makes $f$ continuous at $2$.  
> (c) If $k=1$, what kind of break occurs, and how big is it?

> [!check]- Answer & Why  
> **(a)** From the left, $f(x)=x^2+1$, which settles toward $2^2+1=5$.  
> **(b)** Continuity needs the left limit, right limit, and value to all agree. The right side and the value are both $2k-1$. Set $2k-1=5$, so $k=3$.  
> **(c)** With $k=1$: the right limit and $f(2)$ equal $1$, the left limit equals $5$. The one-sided limits are finite but disagree, so it is a **jump** of size $5-1=4$. A jump cannot be repaired by changing one value.  
> **Why this works:** a two-sided limit exists only if both one-sided limits exist and match. Continuity then adds that the common value must equal $f(2)$.

> [!question] **Problem 4: Speedometer and a limit at infinity**  
> (a) A car's position is $s(t)=3t^2$ meters. Find its instantaneous speed at $t=2$ s. A classmate says, "Setting $h=0$ gives $0/0$, so the speed is undefined." Respond.  
> (b) Find $\displaystyle\lim_{n\to\infty}\frac{3n^2+n}{n^2+5}$. Why can't you just say "$\infty/\infty$"?

> [!check]- Answer & Why  
> **(a)** The average speed over $[2,2+h]$ is
>
> $$
> \frac{3(2+h)^2-3(2)^2}{h}=\frac{12h+3h^2}{h}=12+3h\ \text{m/s}.
> $$
>
> Cancelling the common *factor* $h$ is legal because $h\neq0$ in an actual window. The leftover $12+3h$ sits above $12$ by exactly $3h$, so as $h$ shrinks the averages settle toward $12$ m/s, and this is *proved*, not just suggested by a table. The speed at $t=2$ is **12 m/s**.  
> The classmate is wrong: only the *zero-length* average is $0/0$, and that is a signal to simplify, not a verdict. Instantaneous speed is what the averages settle toward.  
> **(b)** Divide top and bottom by the highest power, $n^2$:
>
> $$
> \frac{3+\frac1n}{1+\frac5{n^2}}\to\frac{3+0}{1+0}=3.
> $$
>
> The quotient law applies because both pieces have finite limits and the denominator's limit ($1$) is nonzero. "$\infty/\infty$" fails because $\infty$ is not a number, so the expression has no fixed value. Here the top and bottom grow at different *rates*, which dividing through by $n^2$ reveals.  
> **Why this works:** both parts use the same move, simplify so that only quantities that settle remain, then apply the laws.

### Novel Transfer Challenge

> [!question] **The filling tank**  
> A water tank fills so that its volume (liters) at minute $t$ is
>
> $$
> V(t)=\begin{cases}4t^2 & 0\le t\le 5\\ 100+40(t-5) & t>5.\end{cases}
> $$
>
> The operator wants to know the **fill rate at exactly $t=5$** (liters per minute).  
> (a) Is $V$ continuous at $t=5$?  
> (b) Find the average rate over the window $[5,\,5+h]$ for $h>0$, and over the window $[5+h,\,5]$ for $h<0$. Simplify both.  
> (c) What does each settle toward as $h\to0$? Does a single fill rate at $t=5$ exist?  
> (d) For the window to the *left* of $t=5$, how close must $\lvert h\rvert$ be so the average rate is within $0.1$ L/min of the settled value?  
> (e) Suppose the second formula were instead $100+30(t-5)$. Is the tank volume still continuous at $5$? Does a single fill rate exist?

> [!check]- Answer & Why  
> **(a)** Left: $4(5)^2=100$. Right: $100+40(0)=100$. Value: $V(5)=100$. All three agree, so $V$ is **continuous** at $5$.  
> **(b)** *Right window* ($h>0$): $\dfrac{V(5+h)-V(5)}{h}=\dfrac{40h}{h}=40$.  
> *Left window* ($h<0$): $\dfrac{V(5)-V(5+h)}{5-(5+h)}=\dfrac{100-4(5+h)^2}{-h}=\dfrac{-40h-4h^2}{-h}=40+4h$. Both simplifications cancel the common *factor* $h$ (nonzero in any real window).  
> **(c)** The right-side averages are always $40$, so they settle at $40$. The left-side averages are $40+4h$, which settle toward $40$. The one-sided limits exist and **agree**, so there is a single fill rate: **40 L/min** at $t=5$.  
> **(d)** The gap above the settled value is exactly $\lvert 4h\rvert$. We need $\lvert4h\rvert<0.1$, so $\lvert h\rvert<0.025$. This is the $\varepsilon$–$\delta$ pattern with slope $4$: $\delta=\varepsilon/4=0.1/4=0.025$.  
> **(e)** Still continuous: the left value is $100$ and the right branch also starts at $100$. But the right-side averages are now always $30$, while the left-side averages still settle toward $40$. The one-sided limits **disagree**, so no single fill rate exists at $t=5$. Continuity does not guarantee a well-defined rate.  
> **Why this works:** the whole chapter appears in one problem. Average rate over a shrinking window supplies the quantity. Factor cancellation (not table-guessing) proves the settling. One-sided limits handle the changing formula. $\varepsilon$–$\delta$ turns "settles" into a measurable tolerance. Continuity checks the join. Part (e) previews the next chapter, where a rate exists only if the secant slopes settle to the same number from both sides.
