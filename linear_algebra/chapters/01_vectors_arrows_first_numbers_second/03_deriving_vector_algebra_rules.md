## Deriving Vector Algebra Rules

### Advance Organizer

In the last two units you learned three moves with arrows: adding them tip-to-tail, stretching them by a number (scalar multiplication), and subtracting them. So far each move was something you *did* to particular arrows.

This unit asks a different question: **which rules are always true, whatever arrows you pick?** If you know a rule is always true, you can rearrange vector expressions with confidence, the way you rearrange equations with numbers.

You will meet three ideas:

- **Commutativity of addition:** *commutative* means "order doesn't matter." For vectors the claim is $\mathbf{u}+\mathbf{v}=\mathbf{v}+\mathbf{u}$.
- **Distributivity of scaling:** scaling "distributes" over addition. The claim is $c(\mathbf{u}+\mathbf{v})=c\mathbf{u}+c\mathbf{v}$.
- **Component-wise derivation:** a proof method that works on *one position of the components at a time*, so ordinary number rules do the work.

**Notation used here.** A vector's components are written as a column, $\mathbf{u}=\begin{bmatrix}u_1\quad u_2\end{bmatrix}$. Here $u_1$ is the horizontal move and $u_2$ is the vertical move (indexed names). From the previous unit, adding vectors means adding matching components, and scaling by $c$ multiplies each component by $c$.

> [!question] Entry Prediction  
> Walker A goes 3 steps east and 1 north, *then* 1 east and 2 north. Walker B starts at the same spot and does the same two trips in the *opposite order*: first 1 east and 2 north, then 3 east and 1 north. Will they end at the same place? Commit to a guess, and to a reason, before opening the answer.
>
> > [!check]- Answer & Why  
> > Yes. Each trip is a displacement, and the finishing spot only depends on the *total* east and the *total* north. Walker A goes $3+1=4$ east and $1+2=3$ north. Walker B goes $1+3=4$ east and $2+1=3$ north. The order of the trips changed, but the totals are sums of ordinary numbers, and ordinary numbers can be added in either order.

### Intuition to Formalism (Concreteness Fading)

#### Step 1: Concrete (the walkers)

Take $\mathbf{u}=\begin{bmatrix}3\quad 1\end{bmatrix}$ and $\mathbf{v}=\begin{bmatrix}1\quad 2\end{bmatrix}$. Walker A follows $\mathbf{u}$ then $\mathbf{v}$. Walker B follows $\mathbf{v}$ then $\mathbf{u}$.

#### Step 2: Representational (picture and table)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 260 190" role="img" aria-labelledby="t1">  
 <title id="t1">(svg_diagram) Parallelogram showing u+v and v+u reaching the same tip</title>  
 <g stroke="currentColor" fill="none" stroke-width="2" color="#444">  
 <line x1="40" y1="160" x2="156" y2="122" marker-end="url(#ah)" />  
 <line x1="160" y1="120" x2="196" y2="42" marker-end="url(#ah)" />  
 <line x1="40" y1="160" x2="78" y2="84" stroke-dasharray="5 3" marker-end="url(#ah)" />  
 <line x1="80" y1="80" x2="196" y2="42" stroke-dasharray="5 3" marker-end="url(#ah)" />  
 <line x1="40" y1="160" x2="196" y2="44" stroke-width="3" color="`#c0392b`" stroke="`#c0392b`" marker-end="url(#ah)" />  
 </g>  
 <g font-size="12" fill="currentColor" font-family="sans-serif">  
 <text x="22" y="176">start</text>  
 <text x="95" y="150">u</text>  
 <text x="182" y="88">v</text>  
 <text x="48" y="112">v</text>  
 <text x="130" y="52">u</text>  
 <text x="205" y="36">end</text>  
 <text x="108" y="110" fill="`#c0392b`">u+v = v+u</text>  
 </g>  
</svg>

Solid path: $\mathbf{u}$ then $\mathbf{v}$. Dashed path: $\mathbf{v}$ then $\mathbf{u}$. Both paths reach the same tip, and the red arrow from the start to that tip is the sum.

|  | East total | North total |
| --- | --- | --- |
| $\mathbf{u}+\mathbf{v}$ | $3+1=4$ | $1+2=3$ |
| $\mathbf{v}+\mathbf{u}$ | $1+3=4$ | $2+1=3$ |

The table shows what the picture hides: each column is just a number addition, and number addition doesn't care about order.

#### Step 3: Abstract (symbols for any vectors)

Let $\mathbf{u}=\begin{bmatrix}u_1\quad u_2\end{bmatrix}$ and $\mathbf{v}=\begin{bmatrix}v_1\quad v_2\end{bmatrix}$ be *any* two vectors.

$$
\mathbf{u}+\mathbf{v}
=\begin{bmatrix}u_1+v_1\\u_2+v_2\end{bmatrix}
=\begin{bmatrix}v_1+u_1\\v_2+u_2\end{bmatrix}
=\mathbf{v}+\mathbf{u}.
$$

| Step | Reason |
| --- | --- |
| First equality | Definition of vector addition: add matching components |
| Second equality | Number addition is commutative, applied *separately* in each position |
| Third equality | Definition of vector addition again, read right to left |

This is a **component-wise derivation**: reduce a vector claim to one claim per position, then settle each with a number rule. Because $u_1,u_2,v_1,v_2$ are placeholders for any numbers, the argument covers every pair of vectors at once. That is a **general argument with symbols**, in the sense of ch00.it11.

### First-Principles Mechanism & Misconceptions

#### Distributivity of scaling, derived the same way

Now the second rule. Let $c$ be any number and $\mathbf{u},\mathbf{v}$ any vectors.

$$
\begin{aligned}
c(\mathbf{u}+\mathbf{v})
&= c\begin{bmatrix}u_1+v_1\\u_2+v_2\end{bmatrix} && \text{definition of addition}\\
&= \begin{bmatrix}c(u_1+v_1)\\c(u_2+v_2)\end{bmatrix} && \text{definition of scaling: multiply each component by } c\\
&= \begin{bmatrix}cu_1+cv_1\\cu_2+cv_2\end{bmatrix} && \text{distributive property of numbers, in each position}\\
&= \begin{bmatrix}cu_1\\cu_2\end{bmatrix}+\begin{bmatrix}cv_1\\cv_2\end{bmatrix} && \text{definition of addition, read backwards}\\
&= c\mathbf{u}+c\mathbf{v} && \text{definition of scaling, read backwards}
\end{aligned}
$$

The only number rule needed was the distributive property you met in ch00.it02. Everything else was unpacking definitions.

#### The picture of distributivity

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 220 190" role="img" aria-labelledby="t2">  
 <title id="t2">(svg_diagram) Doubling u, v, and u+v with c = 2 keeps the parallelogram shape, scaled</title>  
 <g stroke="currentColor" fill="none" stroke-width="2" color="#444">  
 <line x1="30" y1="170" x2="78" y2="146" marker-end="url(#ah2)" />  
 <line x1="30" y1="170" x2="54" y2="122" marker-end="url(#ah2)" />  
 <line x1="30" y1="170" x2="103" y2="97" stroke="#2a7" color="#2a7" marker-end="url(#ah2)" />  
 <line x1="30" y1="170" x2="128" y2="122" stroke-dasharray="5 3" marker-end="url(#ah2)" />  
 <line x1="128" y1="122" x2="178" y2="22" stroke-dasharray="5 3" marker-end="url(#ah2)" />  
 <line x1="30" y1="170" x2="78" y2="72" stroke-dasharray="5 3" marker-end="url(#ah2)" />  
 <line x1="30" y1="170" x2="178" y2="22" stroke="`#c0392b`" color="`#c0392b`" stroke-width="3" marker-end="url(#ah2)" />  
 </g>  
 <g font-size="12" fill="currentColor" font-family="sans-serif">  
 <text x="62" y="165">u</text>  
 <text x="30" y="132">v</text>  
 <text x="108" y="108" fill="#2a7">u+v</text>  
 <text x="100" y="146">2u</text>  
 <text x="40" y="84">2v</text>  
 <text x="118" y="60" fill="`#c0392b`">2(u+v) = 2u+2v</text>  
 </g>  
</svg>

Doubling $\mathbf{u}$ and $\mathbf{v}$ doubles both sides of the small parallelogram, and the whole shape grows to twice its size. So its diagonal, $\mathbf{u}+\mathbf{v}$, is also doubled. Either way you reach the same red arrow.

#### Misconception: "One numeric check proves the rule"

> [!question] Predict → Refute → Repair  
> **Predict.** A classmate tests "$\mathbf{u}-\mathbf{v}=\mathbf{v}-\mathbf{u}$" with $\mathbf{u}=\mathbf{v}=\begin{bmatrix}2\quad 2\end{bmatrix}$ and finds both sides equal $\begin{bmatrix}0\quad 0\end{bmatrix}$. They conclude the rule is true. Is this safe? Try to find a pair that breaks it.
>
> > [!check]- Answer & Why  
> > **Refute.** Not safe. Take $\mathbf{u}=\begin{bmatrix}3\quad 1\end{bmatrix}$ and $\mathbf{v}=\begin{bmatrix}1\quad 2\end{bmatrix}$. Then $\mathbf{u}-\mathbf{v}=\begin{bmatrix}2\quad -1\end{bmatrix}$ but $\mathbf{v}-\mathbf{u}=\begin{bmatrix}-2\quad 1\end{bmatrix}$. These are different arrows, pointing in opposite directions. That one pair is a **counterexample**, and one counterexample kills a rule.
> >
> > **Repair.** A passing example only shows the rule isn't broken *by that pair*. Here the test pair was special, because equal vectors make both sides zero. To *prove* a rule you need a symbol argument that works for every pair. To *disprove* one, a single counterexample is enough. Examples are for discovering and for disproving. Derivations are for proving.

### Contrasting Cases

| Case | Statement | Passes the pair $\mathbf{u}=\begin{bmatrix}3\quad 1\end{bmatrix},\ \mathbf{v}=\begin{bmatrix}1\quad 2\end{bmatrix}$? | Always true? | Why |
| --- | --- | --- | --- | --- |
| A | $\mathbf{u}+\mathbf{v}=\mathbf{v}+\mathbf{u}$ | Yes: both $\begin{bmatrix}4\quad 3\end{bmatrix}$ | **Yes** | Number addition commutes in each position |
| B | $c(\mathbf{u}+\mathbf{v})=c\mathbf{u}+c\mathbf{v}$ | Yes with $c=2$: both $\begin{bmatrix}8\quad 6\end{bmatrix}$ | **Yes** | Number distribution in each position |
| C (non-example) | $\mathbf{u}-\mathbf{v}=\mathbf{v}-\mathbf{u}$ | No: $\begin{bmatrix}2\quad -1\end{bmatrix}\ne\begin{bmatrix}-2\quad 1\end{bmatrix}$ | **No** | Number subtraction doesn't commute: $3-1\ne 1-3$ |
| D (non-example) | $c(\mathbf{u}+\mathbf{v})=c\mathbf{u}+\mathbf{v}$ | Passes with $c=1$, fails with $c=2$ | **No** | Scaling must reach *both* vectors, and the equal-looking case $c=1$ hides this |

The rule that holds and the rule that fails can look equally plausible. What separates them is whether a component-wise argument goes through. For C, the position-by-position step "$u_1-v_1=v_1-u_1$" is false for numbers. For D, the step "$c(u_1+v_1)=cu_1+v_1$" is false for numbers.

**Boundary conditions.** The derivations never used the sign or size of $c$. They hold for $c=0$, negative $c$ and fractional $c$. Nothing used the fact that there are two components either: a vector with three components gets one more matching line in each step, and the argument is otherwise identical.

### Worked-to-Faded Practice

**Worked example.** Check $c(\mathbf{u}+\mathbf{v})=c\mathbf{u}+c\mathbf{v}$ for $c=-3$, $\mathbf{u}=\begin{bmatrix}2\quad -1\end{bmatrix}$, $\mathbf{v}=\begin{bmatrix}4\quad 5\end{bmatrix}$.

- Left side: $\mathbf{u}+\mathbf{v}=\begin{bmatrix}6\quad 4\end{bmatrix}$, so $-3(\mathbf{u}+\mathbf{v})=\begin{bmatrix}-18\quad -12\end{bmatrix}$.
- Right side: $-3\mathbf{u}=\begin{bmatrix}-6\quad 3\end{bmatrix}$, $-3\mathbf{v}=\begin{bmatrix}-12\quad -15\end{bmatrix}$, so the sum is $\begin{bmatrix}-18\quad -12\end{bmatrix}$.

The sides agree. Remember that this only confirms the rule for this one input. The derivation above is what guarantees it for all inputs.

> [!question] Faded Example 1  
> Use the component-wise method to show $\mathbf{u}+\mathbf{v}=\mathbf{v}+\mathbf{u}$ for $\mathbf{u}=\begin{bmatrix}-2\quad 7\end{bmatrix}$, $\mathbf{v}=\begin{bmatrix}5\quad -4\end{bmatrix}$. Fill in the blank: $\mathbf{u}+\mathbf{v}=\begin{bmatrix}-2+5\quad 7+(-4)\end{bmatrix}=\begin{bmatrix}\ ?\quad  \ ?\end{bmatrix}$, and $\mathbf{v}+\mathbf{u}=\begin{bmatrix}5+(-2)\quad -4+7\end{bmatrix}=\begin{bmatrix}\ ?\quad  \ ?\end{bmatrix}$.
>
> > [!check]- Answer & Why  
> > Both equal $\begin{bmatrix}3\quad 3\end{bmatrix}$. In each position the same two numbers are added, just listed in a different order, so the results must match. Signed-number arithmetic confirms it: $-2+5=3$ and $5+(-2)=3$; $7+(-4)=3$ and $-4+7=3$.

> [!question] Faded Example 2  
> Complete the derivation for general symbols:  
> $c(\mathbf{u}+\mathbf{v})=\begin{bmatrix}c(u_1+v_1)\quad c(u_2+v_2)\end{bmatrix}=\begin{bmatrix}\ \_\_\ \quad  \_\_\ \end{bmatrix}=c\mathbf{u}+c\mathbf{v}$.  
> Which number rule fills the blank step?
>
> > [!check]- Answer & Why  
> > The blank is $\begin{bmatrix}cu_1+cv_1\quad cu_2+cv_2\end{bmatrix}$, obtained by the **distributive property of numbers** in each position. Then splitting that column into two columns (adding matching components in reverse) gives $c\mathbf{u}+c\mathbf{v}$.

### Exit Check (Unassisted Production)

> [!question] Mechanism Recall  
> In your own words, why does a component-wise derivation prove $\mathbf{u}+\mathbf{v}=\mathbf{v}+\mathbf{u}$ for *every* pair of vectors, when computing one example does not?
>
> > [!check]- Answer & Why  
> > The derivation uses placeholders $u_1,u_2,v_1,v_2$ that stand for any numbers, and each step uses either a definition or a rule that holds for all numbers. So nothing about the chosen pair is assumed. An example only tests one pair, and there are infinitely many others that were not tested.

> [!question] Discrimination  
> For each statement, decide whether it is **always true** or **false (give a counterexample)**:  
> (a) $2(\mathbf{u}-\mathbf{v})=2\mathbf{u}-2\mathbf{v}$ (b) $\mathbf{u}+\mathbf{v}=\mathbf{u}-\mathbf{v}$ (c) $c(\mathbf{u}+\mathbf{v})=c\mathbf{u}+\mathbf{v}$
>
> > [!check]- Answer & Why  
> > (a) Always true: in each position $2(u_i-v_i)=2u_i-2v_i$ by the number distributive property. (b) False: with $\mathbf{u}=\begin{bmatrix}1\quad 1\end{bmatrix}$, $\mathbf{v}=\begin{bmatrix}1\quad 1\end{bmatrix}$, the left side is $\begin{bmatrix}2\quad 2\end{bmatrix}$ and the right side is $\begin{bmatrix}0\quad 0\end{bmatrix}$. (It would only hold when $\mathbf{v}$ is the zero vector.) (c) False: with $c=2$, $\mathbf{u}=\begin{bmatrix}1\quad 0\end{bmatrix}$, $\mathbf{v}=\begin{bmatrix}0\quad 1\end{bmatrix}$, the left side is $\begin{bmatrix}2\quad 2\end{bmatrix}$ and the right side is $\begin{bmatrix}2\quad 1\end{bmatrix}$.

> [!question] Novel Transfer  
> Using the component-wise method with general symbols, derive $c(\mathbf{u}-\mathbf{v})=c\mathbf{u}-c\mathbf{v}$. Write each step with a reason.
>
> > [!check]- Answer & Why  
> > $c(\mathbf{u}-\mathbf{v})=c\begin{bmatrix}u_1-v_1\quad u_2-v_2\end{bmatrix}$ (definition of subtraction: subtract matching components) $=\begin{bmatrix}c(u_1-v_1)\quad c(u_2-v_2)\end{bmatrix}$ (scaling multiplies each component) $=\begin{bmatrix}cu_1-cv_1\quad cu_2-cv_2\end{bmatrix}$ (number distributive property) $=c\mathbf{u}-c\mathbf{v}$ (definition of subtraction and scaling read backwards). The new rule needed no new idea: only the same three-step pattern of unpacking, using a number rule per position, and repacking.

> [!question] Spiral Link  
> In ch00.it02 you used the distributive property on a *number* expression like $c(a+b)$, and in ch00.it11 you learned that an example is not a derivation. How do these two ideas combine in today's proof of $c(\mathbf{u}+\mathbf{v})=c\mathbf{u}+c\mathbf{v}$?
>
> > [!check]- Answer & Why  
> > The vector rule is built *on top of* the number rule: the distributive property for numbers is what makes each position work. The proof is a derivation (symbols, justified steps) rather than an example, so it covers all vectors. This is the pattern of the course: **turn a new kind of object into numbers position by position, then let old number rules prove the new rule.**

### Retention Anchors

- **Primitives:** vector addition = add matching components; scaling by $c$ = multiply every component by $c$.
- **Rule 1:** $\mathbf{u}+\mathbf{v}=\mathbf{v}+\mathbf{u}$, because number addition commutes in each position. Picture: both orders of tip-to-tail reach the same corner of a parallelogram.
- **Rule 2:** $c(\mathbf{u}+\mathbf{v})=c\mathbf{u}+c\mathbf{v}$, because number multiplication distributes over addition in each position. Picture: scaling a parallelogram scales its diagonal.
- **Causal edge:** vector claim → one number claim per position → old number rule → vector claim proven for all vectors.
- **Refuted misconception:** one passing numeric pair does **not** prove a rule. A symbol derivation proves it, and a single counterexample disproves it.
- **Non-example to remember:** $\mathbf{u}-\mathbf{v}\ne\mathbf{v}-\mathbf{u}$ in general, because number subtraction doesn't commute.
- **Next up (ch01.it04):** measuring how long a single arrow is.
