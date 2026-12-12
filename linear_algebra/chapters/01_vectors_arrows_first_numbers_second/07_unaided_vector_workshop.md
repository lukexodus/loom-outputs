## Unaided Vector Workshop

### Advance Organizer

**Goal.** Take a picture or a word problem, decide which vector operation answers it, compute by hand, and then use a rough sketch to catch any answer that cannot be right.

**What you already own.** Add, scale, and subtract arrows (ch01.it02). Length and unit vectors (ch01.it04). The component formula from ch01.it06, in one sentence: $\mathbf{u}\cdot\mathbf{v}=u_1v_1+u_2v_2$, and this number equals $\|\mathbf{u}\|\,\|\mathbf{v}\|\cos\theta$, where $\theta$ is the angle between the arrows.

**Two new skills.**

1. *Choosing an operation from a geometric question*: reading "how far?", "how much along?", "are they perpendicular?" and matching each to one tool you already have.
2. *Sketch-based sanity check*: a rough drawing, made *before* computing, used to reject answers that are impossible. A sketch cannot prove a number is exactly right. It can prove a number is wrong.

**When this applies.** Any time a problem hands you arrows, points, directions, or "how much of this pushes that way," and you have to pick a formula yourself.

> [!question] Entry Prediction  
> A student must find the length of the shadow that the arrow $\mathbf{p}=(3,4)$ casts onto the direction $\mathbf{d}=(2,0)$. She computes $\mathbf{p}\cdot\mathbf{d}=3\cdot 2+4\cdot 0=6$ and reports "the shadow is 6 long."  
> Without computing anything else, sketch $\mathbf{p}$ and $\mathbf{d}$. What should the shadow length be, and can 6 possibly be right?
>
> > [!check]- Answer & Why  
> > Sketch $\mathbf{p}$ going 3 right and 4 up. Its shadow on the horizontal direction is what remains when you drop it straight down: it reaches 3 to the right. So the shadow length is **3**.  
> > Six is impossible for a second reason too: $\mathbf{p}$ itself has length $\sqrt{3^2+4^2}=5$, and a shadow can never be longer than the arrow that casts it.  
> > The formula was a real one, applied to the wrong ingredient. The shadow recipe from ch01.it05 needs a **unit** direction. $\mathbf{d}=(2,0)$ has length 2, so the dot product came out doubled. Normalizing first gives $\hat{\mathbf{d}}=(1,0)$, and $\mathbf{p}\cdot\hat{\mathbf{d}}=3$.

### Conceptual Why + Worked Example

**Why the steps work.** Each vector operation answers exactly one kind of geometric question. If you can name the question, the operation is not a guess.

| The question in words | What it is asking | Operation |
| --- | --- | --- |
| Net result of two moves in a row | Arrows joined tip to tail | Add components |
| From point $P$ to point $Q$ | Arrow starting at $P$, ending at $Q$ | $Q-P$ (end minus start) |
| How long / how far | Size of an arrow | Length $\sqrt{x^2+y^2}$ |
| Same way, but size 1 | Direction only | Divide by the length |
| How much of $\mathbf{p}$ points along $\mathbf{d}$ | Shadow length | $\mathbf{p}\cdot\hat{\mathbf{d}}$ |
| Are they at right angles | Angle is $90^\circ$ | Dot product equals 0 |
| What angle between them | $\theta$ | $\cos\theta=\dfrac{\mathbf{u}\cdot\mathbf{v}}{\|\mathbf{u}\|\|\mathbf{v}\|}$ |

**Why a sketch earns its place.** A formula carries no warning label. It will happily return 6 when the truth is 3. A sketch gives three free tests:

- **Direction test:** does the answer arrow point into the right region of the picture?
- **Size test:** is the answer too big or too small to fit? (A shadow is never longer than its arrow.)
- **Sign test:** arrows that mostly point the same way give a positive dot product, mostly opposite ways give a negative one, and exactly perpendicular arrows give zero.

**Worked example.** *A push of $\mathbf{p}=(5,5)$ acts on a cart that can only roll up a ramp in direction $\mathbf{d}=(3,4)$. How much of the push acts along the ramp, as a length and as an arrow?*

(svg_diagram)

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 340 290" role="img" font-family="sans-serif" font-size="12">  
<title>(svg_diagram) Sketch of p=(5,5), ramp direction d=(3,4), and the shadow s of p on the ramp direction</title>  
<line x1="40" y1="260" x2="310" y2="260" stroke="currentColor" stroke-width="1" marker-end="url(#ah)" />  
<line x1="40" y1="260" x2="40" y2="15" stroke="currentColor" stroke-width="1" marker-end="url(#ah)" />  
<line x1="40" y1="260" x2="160" y2="100" stroke="currentColor" stroke-opacity="0.5" stroke-width="2" marker-end="url(#ah)" />  
<text x="166" y="112" fill="currentColor">d = (3, 4)</text>  
<line x1="40" y1="260" x2="240" y2="60" stroke="currentColor" stroke-width="2" marker-end="url(#ah)" />  
<text x="246" y="68" fill="currentColor">p = (5, 5)</text>  
<line x1="40" y1="260" x2="208" y2="36" stroke="`#1f6feb`" stroke-width="3" marker-end="url(#ahb)" />  
<text x="150" y="28" fill="`#1f6feb`">shadow s</text>  
<line x1="240" y1="60" x2="208" y2="36" stroke="currentColor" stroke-dasharray="4 3" stroke-width="1.5" />  
<polyline points="203.2,42.4 209.6,47.2 214.4,40.8" fill="none" stroke="currentColor" stroke-width="1" />  
<text x="300" y="276" fill="currentColor">x</text>  
<text x="46" y="22" fill="currentColor">y</text>  
</svg>

**Step 0: sketch first.** $\mathbf{p}$ points up-right at $45^\circ$. $\mathbf{d}$ is steeper, about $53^\circ$. The two are close, so the shadow should be *almost as long as $\mathbf{p}$* and point the same way as $\mathbf{d}$. Predictions: shadow length a little under $\|\mathbf{p}\|\approx 7.07$, direction up-right and steep.

**Step 1: choose the operation.** "How much of $\mathbf{p}$ acts along $\mathbf{d}$" is the shadow question, so: normalize $\mathbf{d}$, then dot.

**Step 2: normalize.** $\|\mathbf{d}\|=\sqrt{9+16}=5$, so $\hat{\mathbf{d}}=\left(\tfrac35,\tfrac45\right)$. *Rationale:* the dot product only measures a shadow when the direction it is measured against has length 1.

**Step 3: shadow length.** $\mathbf{p}\cdot\hat{\mathbf{d}}=5\cdot\tfrac35+5\cdot\tfrac45=3+4=7$.

**Step 4: shadow arrow.** Scale the unit direction by that length: $\mathbf{s}=7\left(\tfrac35,\tfrac45\right)=\left(\tfrac{21}{5},\tfrac{28}{5}\right)=(4.2,\,5.6)$.

**Step 5: check against the sketch.** Length 7 is a little under 7.07 ✓. $\mathbf{s}$ is a positive multiple of $\mathbf{d}$, so it points up-right and steep ✓.

**Step 6: check by an independent route.** The leftover part is $\mathbf{p}-\mathbf{s}=(0.8,\,-0.6)$. Its dot product with $\mathbf{d}$ is $2.4-2.4=0$, so the dashed segment in the sketch really is perpendicular ✓. Pythagoras agrees: $7^2+1^2=50=\|\mathbf{p}\|^2$ ✓ (the leftover has length $\sqrt{0.64+0.36}=1$).

### Faded Example

*A skier glides in direction $\mathbf{a}=(1,1)$. A cliff edge runs in direction $\mathbf{c}=(0,5)$. What angle do the two directions make?*

Fill in each blank before opening the answer.

1. **Sketch.** $\mathbf{a}$ points toward ______; $\mathbf{c}$ points toward ______. My estimate of the angle: ______.
2. **Choose.** The question is "what angle," so the tool is ______.
3. **Compute.** $\mathbf{a}\cdot\mathbf{c}=$ ______. $\|\mathbf{a}\|=$ ______. $\|\mathbf{c}\|=$ ______.
4. **Finish.** $\cos\theta=$ ______, so $\theta=$ ______.
5. **Check.** Does $\theta$ match the estimate from step 1? Is $\cos\theta$ allowed to have this value?

> [!question] Faded Example: fill the blanks  
> Complete steps 1 to 5 on paper, then compare.
>
> > [!check]- Answer & Why
> >
> > 1. $\mathbf{a}$ points up-right, exactly between east and north. $\mathbf{c}$ points straight north. The gap is half of a right angle, so about $45^\circ$.
> > 2. The formula $\cos\theta=\dfrac{\mathbf{u}\cdot\mathbf{v}}{\|\mathbf{u}\|\|\mathbf{v}\|}$.
> > 3. $\mathbf{a}\cdot\mathbf{c}=1\cdot0+1\cdot5=5$. $\|\mathbf{a}\|=\sqrt2$. $\|\mathbf{c}\|=5$.
> > 4. $\cos\theta=\dfrac{5}{\sqrt2\cdot5}=\dfrac1{\sqrt2}$, which is the cosine of $45^\circ$, so $\theta=45^\circ$.
> > 5. Matches the sketch ✓. The value $\tfrac{1}{\sqrt2}\approx0.71$ lies between $-1$ and $1$ ✓, and it is positive, as the sign test predicts for arrows that mostly point the same way.
> >
> > *Why the lengths are in the denominator:* the dot product grows when either arrow is stretched, but the angle does not. Dividing by both lengths removes the stretching and leaves only the angle.

### Boundary Conditions & Failure Modes

The procedure "sketch, choose, compute, check" breaks in these places:

| Failure | What goes wrong | Sketch catches it? |
| --- | --- | --- |
| Dotting with a non-unit direction | Shadow is multiplied by the direction's length (the entry prediction) | Yes: size test |
| Subtracting in the wrong order ($P-Q$ for "from $P$ to $Q$") | Arrow points backward | Yes: direction test |
| Normalizing or finding an angle with $\mathbf{0}=(0,0)$ | Division by length 0 is impossible, and the zero arrow has no direction | No: there is nothing to draw. Notice it in the numbers. |
| Getting $\cos\theta$ above 1 or below $-1$ | Arithmetic slip somewhere | Yes: no angle gives such a value |
| A negative shadow length | Not an error: the push points *against* the ramp direction | Yes: sign test tells you to expect it |

**Limits of the sketch.** A hand sketch separates 3 from 6. It cannot separate 7 from 7.1. After the sketch passes, use a numeric check as well: a perpendicular leftover (dot equals 0), or Pythagoras on the pieces, as in Step 6.

**Limits of the method.** If the problem gives *no* geometric question you can name, do not guess a formula. Re-read until you can say it as "how long," "how much along," "at what angle," or "from here to there."

### Exit Check (Unassisted Problem & Transfer)

> [!question] Part 1: Unassisted problem  
> A sailboat's heading is $\mathbf{h}=(4,3)$. The wind pushes with $\mathbf{w}=(1,7)$.  
> (a) Sketch first: roughly how big should the along-heading part of the wind be compared with $\|\mathbf{w}\|$?  
> (b) Find the length of the part of the wind that acts along the heading.  
> (c) Find that part as an arrow, and check the leftover part with a dot product.
>
> > [!check]- Answer & Why  
> > (a) $\mathbf{w}$ points almost straight up, $\mathbf{h}$ points right and up at about $37^\circ$. The angle between them is large (about $45^\circ$), so the shadow should be noticeably shorter than $\|\mathbf{w}\|=\sqrt{50}\approx7.07$. Something around 5 is plausible.  
> > (b) Shadow question, so normalize $\mathbf{h}$ first: $\|\mathbf{h}\|=5$, $\hat{\mathbf{h}}=(0.8,\,0.6)$. Then $\mathbf{w}\cdot\hat{\mathbf{h}}=0.8+4.2=\mathbf{5}$.  
> > (c) $\mathbf{s}=5(0.8,0.6)=\mathbf{(4,3)}$. Leftover: $\mathbf{w}-\mathbf{s}=(-3,\,4)$. Check: $(-3,4)\cdot(4,3)=-12+12=0$ ✓ perpendicular. Pythagoras: $5^2+5^2=50=\|\mathbf{w}\|^2$ ✓.
> >
> > *Why this works:* the wind splits into one part along the heading and one part at a right angle to it. Only the first part drives the boat forward.

> [!question] Part 2: Transfer (new situation)  
> Three buoys sit at $P=(1,1)$, $Q=(5,4)$, and $R=(-2,5)$.  
> (a) Is the path from $P$ to $Q$ at a right angle to the path from $P$ to $R$?  
> (b) How far apart are $Q$ and $R$? Give the answer two ways, one using subtraction and length, and one using your answer to (a).
>
> > [!check]- Answer & Why  
> > (a) "From $P$ to $Q$" means end minus start: $Q-P=(4,3)$ and $R-P=(-3,4)$. The test is the dot product: $4(-3)+3(4)=-12+12=0$. **Yes, perpendicular.** The sketch agrees: one arrow leans right and up, the other leans left and up, and the corner looks square.  
> > (b) First way: $R-Q=(-7,\,1)$, length $\sqrt{49+1}=\sqrt{50}=5\sqrt2$. Second way: the two paths from $P$ have lengths $5$ and $5$ and meet at a right angle, so the Pythagorean theorem gives $\sqrt{25+25}=\sqrt{50}$ ✓.
> >
> > *Why two ways agree:* the dot-product test and the Pythagorean theorem are two views of the same right angle. When they agree, you have independent confirmation. If they ever disagree, one of them has an arithmetic slip, and the sketch helps you find which.

### Retention Anchors

**Decision triggers (question word → tool).**

- "From here to there" → end minus start.
- "How long / how far" → length.
- "Which way, size 1" → divide by length.
- "How much along" → normalize the direction, then dot.
- "Right angle?" → dot product equals 0.
- "What angle?" → dot over product of lengths, then match a cosine value.

**Invariants (true no matter the numbers).**

- A shadow is never longer than the arrow casting it.
- A shadow arrow is a multiple of the direction it lies along. Its multiplier is positive if the two arrows mostly agree and negative if they mostly oppose.
- Original arrow $=$ shadow $+$ leftover, and the leftover is perpendicular to the direction.
- $\cos\theta$ always lies between $-1$ and $1$.

**Common error traps.**

- Dotting with a direction you did not normalize.
- Subtracting in the wrong order.
- Trusting a formula because it is familiar. The formula is only as good as the ingredients you feed it, and the sketch is how you audit them.
- Skipping the sketch because "it's just arithmetic." The sketch takes ten seconds and is the only check that is independent of the formula you chose.
