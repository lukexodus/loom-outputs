## Chapter 6 Synthesis: Functions of several variables and partial derivatives

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Two-input function f(x,y): one height per floor point"]
    B["Surface: points (x, y, f(x,y))"]
    C["Level curve f(x,y) = c: flat on the input map, constant height"]
    D["Slice: freeze one input, keep the other moving"]
    E["Ordinary one-variable function"]
    F["Partial derivative: slope of that slice (output units per input unit)"]
    G["Contour spacing: equal height steps, small gaps = steep"]
    H["Second partials: fxx, fxy, fyx, fyy"]
    I["fxx > 0: the x-slice bends upward"]
    J["fxy and fyx: one four-corner difference, limits taken in two orders"]
    K["Continuous second partials: fxy = fyx"]
    L["n inputs: n first partials, n squared ordered second partials"]
    M["Squared-error loss: dL/dwi = 2(yhat - t)xi, d2L/dwj dwi = 2 xi xj"]

    A --> B
    A --> C
    A --> D
    D --> E
    E --> F
    D -->|"secant slopes of slices"| G
    C -->|"contours drawn at equal height steps"| G
    F -->|"differentiate a partial again"| H
    H --> I
    H --> J
    J -->|"continuity hypothesis"| K
    F -->|"works for any number of inputs"| L
    L --> M
    K -->|"symmetric second-partial table"| M
```

**How to read it:** The left branch is the picture (surface, contours, slices). The slice is the bridge to calculus, because a partial derivative is just the derivative of a slice. Differentiating again gives the second partials, and the mixed ones are only guaranteed equal under a continuity condition. The algebra keeps working past two inputs, even though the pictures stop.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode to watch |
| --- | --- | --- | --- |
| **Level curve vs slice** | **Level curve** ($f=c$): you want every input pair that gives the *same* height (map view). | **Slice** (freeze one input): you want how height *changes* as one input moves. | Thinking a level curve "climbs" (its height is constant by definition), or treating a slice as if its height were constant. |
| **Close contours vs far contours** | **Close** contours (equal height steps): the surface is *steep* there. | **Far-apart** contours: the surface is *flatter* there. | Reading close contours as "flatter." Rise over run is large when the run is small. |
| **Frozen factor vs frozen term** | The frozen input multiplies the moving one (e.g. $x^2y$ w.r.t. $x$): it **stays** as a constant multiplier. | The frozen input is a separate added piece (e.g. $x^2+y$ w.r.t. $x$): it **differentiates to 0**. | Dropping a multiplier that should stay, or keeping a stray added term that should vanish. |
| **Partial derivative vs "change in both inputs"** | $f_x$ or $f_y$: you move *along one axis* and hold the other. | You move both inputs together: a partial alone does not describe this. | Using $f_x>0$ to claim something about motion in a diagonal direction. Also assuming that having partials means $f$ is continuous or has a tangent plane. |
| **$f_{xx}$ vs $f_{xy}$** | **Pure** second partial $f_{xx}$: how the $x$-slice bends (up if $f_{xx}>0$, same as $f''>0$). | **Mixed** second partial $f_{xy}$: how the slope in one direction changes when the *other* input moves. | Reading $f_{xy}$ as "concavity." It measures interaction between inputs. |
| **Subscript vs Leibniz order** | Subscripts $f_{xy}$: read left to right, **$x$ first**. | $\frac{\partial^2 f}{\partial x\,\partial y}$: read right to left, **$y$ first**. | Mixing conventions between textbooks. Confirm which reading a source uses before comparing answers. |
| **Safe functions vs suspect points** | Polynomials, exponentials, sines, cosines and their combinations: $f_{xy}=f_{yx}$ wherever defined. | Piecewise formulas or divisions by zero (the counterexample has $f_{xy}(0,0)=-1\neq 1=f_{yx}(0,0)$): check continuity before swapping. | Treating $f_{xy}=f_{yx}$ as a notational law instead of a theorem with a hypothesis. |
| **Drawing vs algebra** | One or two inputs: you can sketch surfaces and contours. | Three or more inputs: use slice and level-set *algebra* only. | Believing the rules stop working when you can no longer draw. They don't (but $n$ inputs give $n$ first and $n^2$ ordered second partials). |

### Interleaved Practice Set

> [!question] **Problem 1: Slice, partial, mixed partial, and contour in one function**  
> Let $f(x,y)=x^2y+3y^2$.  
> (a) Find $f_x$ and $f_y$ at $(2,1)$.  
> (b) Confirm your $f_x$ value by freezing $y=1$ and differentiating the resulting one-variable function.  
> (c) Compute $f_{xy}$ (subscript reading, $x$ first) and $\frac{\partial^2 f}{\partial x\,\partial y}$ (Leibniz reading, $y$ first). Are they equal here, and why are you allowed to expect that?  
> (d) The point $(2,1)$ sits on the level curve $f=7$. A friend says the slice $y=1$ is "the same contour." Is it?

> [!check]- Answer & Why  
> **(a)** $f_x = 2xy$, so $f_x(2,1)=4$. Here $y$ is a *factor* of $x^2y$, so it stays; $3y^2$ has no $x$, so it is a separate piece and differentiates to 0. $f_y = x^2+6y$, so $f_y(2,1)=4+6=10$. Here $x^2$ is a frozen *term* and $6y$ comes from $3y^2$.
>
> **(b)** Freezing $y=1$ gives $g(x)=x^2+3$, and $g'(2)=4$. This matches $f_x(2,1)=4$, as it should: the partial is the slope of that slice.
>
> **(c)** $f_{xy}=\frac{\partial}{\partial y}(2xy)=2x$ (the subscript reading differentiates $x$ first, then $y$). $\frac{\partial^2 f}{\partial x\,\partial y}=\frac{\partial}{\partial x}(x^2+6y)=2x$ (the Leibniz reading differentiates $y$ first, then $x$). Both equal $2x$, which is 4 at $(2,1)$. They match because $f$ is a polynomial, so its second partials are continuous and the two limit orders can swap.
>
> **(d)** No. Along the slice $y=1$, the height is $x^2+3$, which changes (at $x=3$ it is 12, not 7). A level curve holds *height* constant, which forces $y$ to adjust as $x$ changes. A slice holds an *input* constant and lets height change.

> [!question] **Problem 2: Contour spacing, secant slopes, and a partial**  
> The bowl $f(x,y)=x^2+y^2$ has contours drawn at heights $4$, $16$, and $28$ (equal steps of 12). Along the positive $x$-axis these contours cross at $x=2$, $x=4$, and $x=\sqrt{28}\approx 5.29$.  
> (a) Find the horizontal gap between consecutive contours.  
> (b) Find the secant slope (rise over run) across each gap.  
> (c) Compute $f_x(4,0)$ and say where it falls relative to your two secant slopes.  
> (d) In one sentence, explain why the contours get tighter outward.

> [!check]- Answer & Why  
> **(a)** The gaps are $4-2=2$ and $5.29-4\approx 1.29$.
>
> **(b)** Both height steps are 12, so the secant slopes are $12/2=6$ and $12/1.29\approx 9.3$. (These match $x_1+x_2$ for a slice of $x^2$: $2+4=6$ and $4+5.29\approx 9.3$.)
>
> **(c)** $f_x=2x$, so $f_x(4,0)=8$. The point $x=4$ is where the two intervals meet, and the true slope there falls between the average slope on the left (6) and the average slope on the right (about 9.3).
>
> **(d)** Equal height steps over a steepening slice need smaller horizontal gaps, so closer contours mean steeper terrain, not flatter.

> [!question] **Problem 3: The saddle, its contours, and its curvature**  
> Let $g(x,y)=x^2-y^2$.  
> (a) Describe the level curves for $c=0$, $c=4$, and $c=-4$.  
> (b) Compute $g_{xx}$, $g_{yy}$, and $g_{xy}$. What does the sign of each pure second partial say about the $x$-slice and $y$-slice?  
> (c) A friend says: "$g_x(1,1)=2>0$, so the $c=0$ level curve is climbing at $(1,1)$." What's wrong?

> [!check]- Answer & Why  
> **(a)** For $c=0$: $x^2=y^2$, which is the pair of crossing lines $y=x$ and $y=-x$ (the one contour that touches itself). For $c=4$: $x^2-y^2=4$ is a hyperbola opening left and right, with vertices at $(\pm2,0)$. For $c=-4$: $y^2-x^2=4$ is a hyperbola opening up and down, with vertices at $(0,\pm2)$.
>
> **(b)** $g_x=2x$, so $g_{xx}=2>0$: the $x$-slice bends *upward* (like $x^2$). $g_y=-2y$, so $g_{yy}=-2<0$: the $y$-slice bends *downward*. $g_{xy}=\frac{\partial}{\partial y}(2x)=0$. The two slices bend in opposite ways, which is what a saddle is.
>
> **(c)** Two mistakes are tangled together. First, $g_x(1,1)=2$ is the slope of the $x$-slice with $y$ frozen at 1, so it describes motion along the $x$-axis direction, not along the contour. Second, the contour is a path where *height is constant* by definition, so it cannot climb. Along $y=x$, both inputs move at once, and a single partial doesn't describe that.

> [!question] **Problem 4: Two-parameter squared-error loss**  
> A model predicts $\hat y = w_1x_1+w_2x_2$ with loss $L=(\hat y-t)^2$. Take $x_1=2$, $x_2=3$, target $t=1$, and weights $w_1=1$, $w_2=0$.  
> (a) Compute $\hat y$ and the error $\hat y-t$.  
> (b) Compute $\frac{\partial L}{\partial w_1}$ and $\frac{\partial L}{\partial w_2}$.  
> (c) Compute all four ordered second partials.  
> (d) If a model had 100 parameters, how many ordered second partials would there be, and how many *distinct* values at most? Why is the reduction legitimate?

> [!check]- Answer & Why  
> **(a)** $\hat y=1\cdot2+0\cdot3=2$, so the error is $2-1=1$.
>
> **(b)** Using $\frac{\partial L}{\partial w_i}=2(\hat y-t)x_i$: $\frac{\partial L}{\partial w_1}=2(1)(2)=4$ and $\frac{\partial L}{\partial w_2}=2(1)(3)=6$. Both are positive, so raising either weight (others held) would *increase* the loss at this point.
>
> **(c)** Using $\frac{\partial^2L}{\partial w_j\partial w_i}=2x_ix_j$: $L_{11}=2(2)(2)=8$, $L_{12}=L_{21}=2(2)(3)=12$, $L_{22}=2(3)(3)=18$. The pure ones are positive, so each slice bends upward (bowl-like). None of these depend on $w$ or $t$.
>
> **(d)** There are $100^2=10{,}000$ ordered second partials. Because $L$ is a polynomial in the weights, its second partials are continuous, so $L_{ij}=L_{ji}$ and the distinct values number at most $\frac{100\cdot101}{2}=5050$. The continuity hypothesis is what makes the symmetry a theorem rather than an assumption.

### Novel Transfer Challenge

> [!question] **A fertilizer and water experiment (with a surprise third input)**  
> A farmer models grain yield $Y$ (kg per plot) as a function of fertilizer $n$ (kg) and water $w$ (kiloliters):
>
> $$
> Y(n,w)=4n+6w-n^2-w^2-nw.
> $$
>
> (a) At $(n,w)=(1,2)$, compute $Y_n$ and $Y_w$ with units, and interpret each in plain words.  
> (b) A helper says: "$Y_n=0$ here, so this is the best possible yield." Is that right? Find where *both* partials are zero.  
> (c) Compute $Y_{nn}$, $Y_{ww}$, $Y_{nw}$, and $Y_{wn}$. What does $Y_{nw}$ mean for the farmer? Does it matter which order you differentiate in?  
> (d) The farmer adds sunlight hours $h$, so $Y(n,w,h)=4n+6w-n^2-w^2-nw+0.5\,wh$. How many first partials and ordered second partials are there now? Compute $Y_h$ and $Y_{wh}$.

> [!check]- Answer & Why  
> **(a)** $Y_n=4-2n-w=4-2-2=0$ kg grain per kg fertilizer. $Y_w=6-2w-n=6-4-1=1$ kg grain per kL water. In words: with water held at 2 kL, a little more fertilizer doesn't change yield to first order, but with fertilizer held at 1 kg, each extra kL of water adds about 1 kg of grain.
>
> **(b)** No. $Y_n=0$ only says the $n$-slice (with $w=2$ frozen) is flat at its top. $Y_w=1\neq0$, so the surface is still rising in the $w$ direction. A peak needs *both* partials zero: solving $4-2n-w=0$ and $6-2w-n=0$ gives $w=4-2n$, then $6-8+4n-n=0$, so $n=\tfrac23$ and $w=\tfrac83$. Check: $Y_n=4-\tfrac43-\tfrac83=0$ and $Y_w=6-\tfrac{16}3-\tfrac23=0$. (Because every quadratic term is negative, the surface is an upside-down bowl and the level curves are closed loops around that point.)
>
> **(c)** $Y_{nn}=-2$ and $Y_{ww}=-2$: each slice bends downward (diminishing returns). $Y_{nw}=\frac{\partial}{\partial w}(4-2n-w)=-1$ and $Y_{wn}=\frac{\partial}{\partial n}(6-2w-n)=-1$. Meaning: as you add fertilizer, the benefit of each extra kL of water *shrinks* by 1 kg per kL per kg of fertilizer. The two orders agree because $Y$ is a polynomial, so its second partials are continuous.
>
> **(d)** With three inputs there are 3 first partials and $3^2=9$ ordered second partials. $Y_h=0.5w$ (here $w$ is a factor of $0.5wh$, so it stays). Then $Y_{wh}=\frac{\partial}{\partial w}(Y_h)$... more carefully, $Y_w=6-2w-n+0.5h$, so $Y_{wh}=\frac{\partial}{\partial h}(Y_w)=0.5$, and $Y_{hw}=\frac{\partial}{\partial w}(0.5w)=0.5$ as well. The slice-and-freeze rules work unchanged with a third input, even though you can no longer draw the surface.
