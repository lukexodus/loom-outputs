## Linear Combinations and Span

### Advance Organizer

In Chapter 1 you learned to *do* things with arrows. You added two tip to tail, stretched or flipped one with a number (scalar multiplication), and subtracted one from another. In every case you were handed the arrows and asked for the result.

Chapter 2 turns the question around: **if you are only allowed to use certain arrows as moves, which destinations can you reach?**

This matters because a picture can answer "is this destination reachable?" before you solve any equation. It also tells you when an equation has no solution, so you do not waste effort looking for one.

**Notation used in this unit:**

- An arrow is written with square brackets, $[2,\,1]$: 2 across, 1 up. Its tip, when the tail sits at the origin, is the point $(2,1)$.
- A **scalar** is an ordinary number such as $3$, $-2$, or $\tfrac12$.
- "The plane" means the whole flat sheet of the $x$-$y$ axes, extending forever in every direction.

> [!question] Entry Prediction  
> You start at the origin. You have two kinds of move, and you may use each as many times as you like, backwards or forwards, even in fractions of a move.
>
> **Case 1:** move $\mathbf{a}=[1,\,0]$ (one step east) and move $\mathbf{b}=[0,\,1]$ (one step north). Can you reach $(3,-2)$?
>
> **Case 2:** move $\mathbf{c}=[1,\,2]$ and move $\mathbf{d}=[2,\,4]$. Can you reach $(3,0)$?
>
> Commit to a yes or no for each, with a one-line reason, before you read on.

> [!check]- Answer & Why  
> **Case 1: yes.** Use $\mathbf a$ three times forward and $\mathbf b$ twice backward: $3[1,0] + (-2)[0,1] = [3,-2]$.
>
> **Case 2: no.** The arrow $\mathbf d$ is just $\mathbf c$ stretched by 2, so it points the same way and adds no new direction. Any mix $s\mathbf c + t\mathbf d$ equals $(s+2t)\,\mathbf c$, a single number times $\mathbf c$. Every reachable point has the form $(m, 2m)$, and $(3,0)$ is not of that form because $0 \neq 2\cdot 3$.
>
> The lesson is that what you can reach depends on the *directions* of your arrows, not on how many arrows you have.

### Intuition to Formalism (Concreteness Fading)

#### Concrete: a crane with two knobs

A crane on a warehouse floor starts at the origin and has two knobs.

- Knob 1 moves the hook by $\mathbf u = [2,\,1]$ per full turn.
- Knob 2 moves it by $\mathbf v = [-1,\,1]$ per full turn.

Turning a knob backwards reverses the move, and half a turn gives half the move. Where can the hook end up?

If you turn knob 1 by $s$ turns and knob 2 by $t$ turns, the hook's displacement is $s\mathbf u + t\mathbf v$. This is scalar multiplication (stretching or flipping each arrow) followed by tip-to-tail addition.

#### Representational: a table and a picture

| Knob 1 turns $s$ | Knob 2 turns $t$ | Displacement $s[2,1]+t[-1,1]$ | Hook ends at |
| --- | --- | --- | --- |
| 1 | 0 | $[2,1]$ | $(2,1)$ |
| 0 | 1 | $[-1,1]$ | $(-1,1)$ |
| 1 | 1 | $[1,2]$ | $(1,2)$ |
| $\tfrac12$ | 0 | $[1,\tfrac12]$ | $(1,\tfrac12)$ |
| $-1$ | 2 | $[-4,1]$ | $(-4,1)$ |
| 0 | 0 | $[0,0]$ | $(0,0)$ |

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 300 300" width="320" role="img">  
 <title>Destinations reachable from the origin using u=[2,1] and v=[-1,1] with weights -1, 0, 1 (svg_diagram)</title>  
 <line x1="0" y1="150" x2="300" y2="150" stroke="currentColor" stroke-width="1" opacity="0.4" />  
 <line x1="150" y1="0" x2="150" y2="300" stroke="currentColor" stroke-width="1" opacity="0.4" />  
 <line x1="150" y1="150" x2="198" y2="126" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
 <line x1="150" y1="150" x2="127" y2="126" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
 <line x1="200" y1="125" x2="175" y2="100" stroke="currentColor" stroke-width="1" stroke-dasharray="4 3" />  
 <line x1="125" y1="125" x2="175" y2="100" stroke="currentColor" stroke-width="1" stroke-dasharray="4 3" />  
 <circle cx="125" cy="200" r="3" fill="currentColor" />  
 <circle cx="100" cy="175" r="3" fill="currentColor" />  
 <circle cx="75" cy="150" r="3" fill="currentColor" />  
 <circle cx="175" cy="175" r="3" fill="currentColor" />  
 <circle cx="150" cy="150" r="3" fill="currentColor" />  
 <circle cx="125" cy="125" r="3" fill="currentColor" />  
 <circle cx="225" cy="150" r="3" fill="currentColor" />  
 <circle cx="200" cy="125" r="3" fill="currentColor" />  
 <circle cx="175" cy="100" r="3" fill="currentColor" />  
 <text x="206" y="120" font-size="13" fill="currentColor">u</text>  
 <text x="108" y="120" font-size="13" fill="currentColor">v</text>  
 <text x="180" y="94" font-size="13" fill="currentColor">u+v</text>  
 <text x="154" y="165" font-size="12" fill="currentColor">O</text>  
 <text x="288" y="144" font-size="12" fill="currentColor">x</text>  
 <text x="154" y="12" font-size="12" fill="currentColor">y</text>  
</svg>

*Each grid line is 1 unit (25 px). The nine dots are the destinations when both weights are $-1$, $0$, or $1$. They form a tilted grid, and the dashed edges complete the parallelogram for $\mathbf u+\mathbf v$.*

Whole-number turns give a tilted grid of dots. Fractional turns fill in the spaces between the dots, so the real question is whether *every* point of the plane gets filled.

#### Abstract: the definitions

A scalar used in this way is called a **weight**.

- A **linear combination** of arrows $\mathbf u$ and $\mathbf v$ is any arrow of the form $s\mathbf u + t\mathbf v$, where the weights $s$ and $t$ can be any numbers: positive, negative, zero, or fractional.
- The **span** of $\mathbf u$ and $\mathbf v$ is the set of *all* their linear combinations. Geometrically, it is every point the tip can reach from the origin. We write it $\operatorname{span}\{\mathbf u,\mathbf v\}$.

#### Worked Example 1: computing one combination

**Task:** For $\mathbf u=[2,1]$ and $\mathbf v=[-1,1]$, compute $3\mathbf u - 2\mathbf v$.

1. **Rewrite subtraction as a combination.** $3\mathbf u - 2\mathbf v = 3\mathbf u + (-2)\mathbf v$, so the weights are $s=3$ and $t=-2$. This puts it in the form $s\mathbf u + t\mathbf v$.
2. **Scale each arrow component by component.** $3\mathbf u=[6,3]$ and $(-2)\mathbf v=[2,-2]$. The negative weight flips $\mathbf v$ and doubles its length.
3. **Add tip to tail, component by component.** $[6,3]+[2,-2]=[8,1]$.

**Result:** the hook ends at $(8,1)$.

#### Worked Example 2: predict first, then confirm

**Task:** Can $\mathbf u=[2,1]$ and $\mathbf v=[-1,1]$ reach $(5,4)$? If so, with what weights?

1. **Predict from the picture.** $\mathbf u$ climbs gently to the right, while $\mathbf v$ climbs steeply to the left. They point along different lines, so by the parallelogram picture they should be able to steer anywhere. Prediction: yes.
2. **Translate to equations.** We need $s[2,1]+t[-1,1]=[5,4]$. Matching components gives $2s-t=5$ and $s+t=4$.
3. **Eliminate $t$.** Adding the equations cancels $t$, since $-t+t=0$. This gives $3s=9$, so $s=3$.
4. **Back-substitute.** $3+t=4$, so $t=1$.
5. **Check by substitution.** $3[2,1]+1[-1,1]=[6,3]+[-1,1]=[5,4]$ ✓.

**The same steps work for any target** $(a,b)$. Adding $2s-t=a$ and $s+t=b$ gives $3s=a+b$, so $s=\tfrac{a+b}{3}$. Then $t=b-s=\tfrac{2b-a}{3}$. Check: $2s-t=\tfrac{2a+2b-2b+a}{3}=a$ ✓ and $s+t=\tfrac{a+b+2b-a}{3}=b$ ✓. These weights exist for every $a$ and $b$, so $\operatorname{span}\{\mathbf u,\mathbf v\}$ is the **entire plane**.

#### Faded Example 1: finish the solution

> [!question] Faded Example 1  
> Arrows $\mathbf p=[1,1]$ and $\mathbf q=[1,-1]$, target $(5,1)$. The component equations are already set up: $s+t=5$ and $s-t=1$. Finish: find $s$ and $t$, then check by substitution.

> [!check]- Answer & Why  
> Add the equations. The $t$ terms cancel, leaving $2s=6$, so $s=3$. Then $3+t=5$ gives $t=2$.
>
> Check: $3[1,1]+2[1,-1]=[3+2,\;3-2]=[5,1]$ ✓.
>
> Adding was the right move because the coefficients of $t$ were $+1$ and $-1$, which cancel exactly.

#### Faded Example 2: more steps yours

> [!question] Faded Example 2  
> Arrows $\mathbf a=[3,1]$ and $\mathbf b=[1,2]$, target $(7,-1)$.  
> (i) Predict from directions alone whether it is reachable.  
> (ii) Set up the two component equations.  
> (iii) Solve for the weights and check.

> [!check]- Answer & Why  
> (i) $\mathbf a$ is shallow and $\mathbf b$ is steep, so they point in different directions. Prediction: reachable.
>
> (ii) $3s+t=7$ and $s+2t=-1$.
>
> (iii) Double the first equation: $6s+2t=14$. Subtract the second: $5s=15$, so $s=3$. Then $t=7-9=-2$.
>
> Check: $3[3,1]+(-2)[1,2]=[9,3]+[-2,-4]=[7,-1]$ ✓.
>
> The prediction made the algebra a confirmation instead of a hunt. Different directions guarantee that a solution exists.

### First-Principles Mechanism & Misconceptions

#### Why a combination reaches where it does

Think of each weight as a dial controlling one direction.

- With only $\mathbf u$, the tip of $s\mathbf u$ slides back and forth along one line through the origin, in both directions, because $s$ can be negative.
- Adding a second arrow $\mathbf v$ in a *different* direction lets you step off that line.

**Why two different directions fill the whole plane.** Pick any target $T$. Draw the line through the origin along $\mathbf u$, and the line through $T$ along $\mathbf v$. Two lines in the plane that are not parallel (parallel means running along the same direction, whether pointing the same way or opposite ways) cross at exactly one point $P$. This is the same fact as "one simultaneous solution" for two lines.

- $P$ lies on the first line, so $P=s\mathbf u$ for some weight $s$.
- The step from $P$ to $T$ lies along the second line, so $T-P=t\mathbf v$ for some weight $t$.
- Hence $T=s\mathbf u+t\mathbf v$.

**When this breaks.** If $\mathbf v$ is along the same line as $\mathbf u$, the two lines are parallel or identical. They never meet in exactly one point, and the argument has nothing to land on.

```mermaid
flowchart TD
    A["Two arrows u and v"] --> B{"Are both the zero arrow?"}
    B -- "yes" --> P["Span is a single point: the origin"]
    B -- "no" --> C{"Is one arrow a scalar multiple of the other?"}
    C -- "yes" --> L["Span is a line through the origin"]
    C -- "no" --> Q["Span is the whole plane"]
```

The zero arrow counts as a scalar multiple of every arrow, because $[0,0]=0\cdot\mathbf v$. This is why a zero arrow paired with a nonzero one gives a line.

#### Boundary conditions

- **The origin is always in the span.** Setting both weights to $0$ gives $[0,0]$.
- **A single nonzero arrow gives a full line, not a ray.** For $\mathbf w=[2,-1]$ the tips include $(2,-1)$, $(-2,1)$, $(1,-\tfrac12)$, and $(0,0)$, running off in both directions.
- **The only arrow whose span is a point** is the zero arrow, since every multiple of $[0,0]$ is $[0,0]$.

#### Misconception refutation: Predict, Refute, Repair

> [!question] Predict  
> A classmate says: "Any two arrows span the whole plane, because two arrows make a grid." Test this with $\mathbf c=[1,2]$ and $\mathbf d=[-2,-4]$. What do you predict the span is, and can they reach $(1,0)$?

> [!check]- Answer & Why  
> **Prediction:** a line only, and $(1,0)$ is not reachable.
>
> **Refute.** Notice $\mathbf d=-2\mathbf c$. Then $s\mathbf c+t\mathbf d=s\mathbf c-2t\mathbf c=(s-2t)\,\mathbf c$, which is one number times $\mathbf c$.
>
> Suppose $(s-2t)\,[1,2]=[1,0]$. Writing $m=s-2t$, the first components give $m=1$ and the second give $2m=0$. These contradict each other, so $(1,0)$ is unreachable. This single counterexample defeats the claim.
>
> **Repair.** Two arrows span the plane exactly when neither is a scalar multiple of the other, that is, when they point in genuinely different directions. Having two arrows is not enough; the *directions* must differ.

Length is irrelevant to this test. Arrows $[1,2]$ and $[3,6]$ look different, but $[3,6]=3[1,2]$, so they span only a line.

### Contrasting Cases

| Pair of arrows | Is one a scalar multiple of the other? | Span | What you can say by looking |
| --- | --- | --- | --- |
| $[2,1]$ and $[-1,1]$ | No | Whole plane | Different slopes, so the tilted grid fills the plane |
| $[1,0]$ and $[0,1]$ | No | Whole plane | East and north, so the usual grid |
| $[1,2]$ and $[1,2.1]$ | No ($k=1$ forced, but $2\ne2.1$) | Whole plane | Nearly parallel, yet different directions, so reach is still everywhere (large weights needed) |
| $[1,2]$ and $[-2,-4]$ | Yes: $[-2,-4]=-2[1,2]$ | Line $\{(m,2m)\}$ | Opposite ways along one line |
| $[1,2]$ and $[3,6]$ | Yes: $[3,6]=3[1,2]$ | Line $\{(m,2m)\}$ | Different lengths, same line |
| $[0,0]$ and $[3,1]$ | Yes: $[0,0]=0\cdot[3,1]$ | Line through $(3,1)$ | The zero arrow adds nothing |
| $[0,0]$ and $[0,0]$ | Yes | Single point $(0,0)$ | No move available |

**Non-example, side by side.** "Two arrows of different lengths span more than one arrow." This is false: $[1,2]$ and $[3,6]$ have different lengths but span only a line. The reverse trap is also false: arrows that look almost identical, such as $[1,2]$ and $[1,2.1]$, can still span the whole plane. Only direction matters.

### Exit Check (Unassisted Production)

> [!question] 1. Mechanism recall  
> In your own words, define "linear combination" and "span" for two arrows $\mathbf u,\mathbf v$. Then compute $2\mathbf a-3\mathbf b$ for $\mathbf a=[1,4]$ and $\mathbf b=[2,-1]$.

> [!check]- Answer & Why  
> A linear combination is any arrow $s\mathbf u+t\mathbf v$ with weights $s,t$ that can be any numbers. The span is the set of all such arrows, which is every point the tip can reach from the origin.
>
> $2\mathbf a-3\mathbf b=2\mathbf a+(-3)\mathbf b=[2,8]+[-6,3]=[-4,11]$. The weights are $2$ and $-3$. Subtracting is adding a negatively weighted arrow, so it is still a linear combination.

> [!question] 2. Discrimination  
> Without solving any equations, say whether the span is a point, a line, or the whole plane:  
> (a) $[4,-6]$ and $[-2,3]$  
> (b) $[3,1]$ and $[1,3]$  
> (c) $[5,5]$ and $[0,0]$  
> (d) Is $(2,5)$ reachable using the arrows in (a)?

> [!check]- Answer & Why  
> (a) **Line.** $[4,-6]=-2[-2,3]$, so one is a scalar multiple of the other.
>
> (b) **Whole plane.** $[3,1]$ is shallow and $[1,3]$ is steep, and neither is a multiple of the other.
>
> (c) **Line.** $[0,0]=0\cdot[5,5]$, so only the direction $[5,5]$ is available, giving the line $y=x$.
>
> (d) **No.** The span in (a) is all multiples of $[-2,3]$, so every point has the form $(-2m,\,3m)$. Matching $x=2$ forces $m=-1$, which gives $y=-3\ne5$.

> [!question] 3. Novel transfer  
> Arrows $\mathbf e=[1,1]$ and $\mathbf f=[1,2]$. (i) Predict whether $(4,7)$ is reachable. (ii) Find weights $s,t$ with $s\mathbf e+t\mathbf f=[4,7]$ and check them.

> [!check]- Answer & Why  
> (i) $\mathbf e$ has slope 1 and $\mathbf f$ has slope 2, so they point in different directions. Prediction: reachable.
>
> (ii) The equations are $s+t=4$ and $s+2t=7$. Subtracting the first from the second gives $t=3$, and then $s=1$.
>
> Check: $1[1,1]+3[1,2]=[1,1]+[3,6]=[4,7]$ ✓.

> [!question] 4. Spiral link (Chapter 1, Adding, Scaling, and Subtracting)  
> In Chapter 1 you computed $\mathbf a+\mathbf b$ and $\mathbf a-\mathbf b$ for $\mathbf a=[3,1]$ and $\mathbf b=[1,2]$. Rewrite each as a linear combination, giving the weights, and state the result.

> [!check]- Answer & Why  
> $\mathbf a+\mathbf b=1\mathbf a+1\mathbf b$, with weights $1$ and $1$, and equals $[4,3]$.
>
> $\mathbf a-\mathbf b=1\mathbf a+(-1)\mathbf b$, with weights $1$ and $-1$, and equals $[2,-1]$.
>
> The Chapter 1 operations are special cases of linear combinations with particular weights. Linear combinations let you choose *any* weights, and the span collects every result.

### Retention Anchors

**Primitives**

- **Weight** = any scalar attached to an arrow in a combination.
- **Linear combination** of $\mathbf u,\mathbf v$ = $s\mathbf u+t\mathbf v$ with any weights.
- **Span** = the set of all linear combinations = every point reachable from the origin.
- **Span has three possible shapes** (for the arrows in this unit): a point (both arrows zero), a line through the origin, or the whole plane.

**Causal edges**

- Each weight dials how far you slide along one arrow's direction, so two dials give two independent slides.
- Different directions → the two lines (one through the origin along $\mathbf u$, one through the target along $\mathbf v$) cross at exactly one point → every target is reachable → span is the plane.
- Same line (one arrow is a scalar multiple of the other) → the second arrow only slides you along the line you already had → span is a line (or a point if both are zero).
- Predict from directions first, then solve; the algebra confirms the weights.

**Refuted misconception**

- ✗ "Any two arrows span the whole plane."
- ✓ Two arrows span the plane only when neither is a scalar multiple of the other. The counterexample $[1,2]$ and $[-2,-4]$ reaches only the line $\{(m,2m)\}$, and $(1,0)$ is unreachable. Length is irrelevant; direction decides.

The next unit sharpens "different direction" into a precise test for when an extra arrow adds something new.
