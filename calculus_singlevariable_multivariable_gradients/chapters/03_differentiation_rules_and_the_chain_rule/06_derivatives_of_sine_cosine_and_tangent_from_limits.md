## Derivatives of sine, cosine, and tangent from limits

### Advance Organizer

**Where you are.** This is Chapter 3, on differentiation rules. Your toolkit so far has the power rule, the sum and constant-multiple rules, the product, reciprocal, and quotient rules, the chain rule, $e^x$, and $\ln x$. None of these can handle waves: the repeating back-and-forth motion of a spring, a pendulum, a sound, or a point circling a wheel.

**Problem solved.** By the end you will be able to derive, not memorize, $\frac{d}{dx}\sin x$, $\frac{d}{dx}\cos x$, and $\frac{d}{dx}\tan x$. You will also differentiate trig functions with layers inside them, such as $\sin(3x^2)$.

**Four refreshers (one sentence each):**

- **Quotient rule (ch03.it02):** $(f/g)'=\dfrac{f'g-fg'}{g^2}$, valid only where $g(x)\neq 0$.
- **Chain rule (ch03.it03):** $(f\circ g)'(x)=f'(g(x))\cdot g'(x)$, so rates multiply along a pipeline of layers.
- **Squeeze theorem (ch03.it05):** in radians, $\lim_{\theta\to0}\frac{\sin\theta}{\theta}=1$ and $\lim_{\theta\to0}\frac{\cos\theta-1}{\theta}=0$.
- **Rotations (ch00.it13):** composing a rotation by $x$ with a rotation by $h$ gives the angle-addition identities $\sin(x+h)=\sin x\cos h+\cos x\sin h$ and $\cos(x+h)=\cos x\cos h-\sin x\sin h$.

**Radians only.** Every formula in this unit assumes angles are measured in radians. The boundary section below shows exactly what breaks in degrees.

> [!question] Entry Prediction  
> Picture the graph of $\sin x$. It starts at 0, climbs to 1 at $x=\pi/2$ (level at the top of the hump), and returns through 0 at $x=\pi$. Recall that for tiny angles in radians, $\sin h\approx h$.
>
> 1. What slope should the graph of $\sin x$ have at $x=0$?
> 2. Which of $\cos x,\ -\cos x,\ \sin x,\ -\sin x$ could be $\frac{d}{dx}\sin x$? Test each at $x=0$ and at $x=\pi/2$.
> 3. The graph of $\cos x$ passes through $x=\pi/2$ going from positive values toward negative ones. Is its slope there positive or negative? Can $+\sin x$ be the derivative of $\cos x$?
>
> Commit to answers before opening the key.

> [!check]- Answer & Why
>
> 1. **Slope 1.** The secant slope from $0$ to $h$ is $\frac{\sin h-\sin 0}{h}=\frac{\sin h}{h}$, which settles toward 1 by the squeeze result.
> 2. **Only $\cos x$ survives.** At $x=0$ the slope is 1, and $\cos 0=1$, while $-\cos 0=-1$ and $\pm\sin 0=0$ fail. At $x=\pi/2$ the top of the hump is level, so the slope is 0, and $\cos(\pi/2)=0$ fits.
> 3. **Negative.** The graph tilts downward there, so rise over run is negative. But $\sin(\pi/2)=+1$, so $+\sin x$ fails, and $-\sin x$ (value $-1$) is the candidate. The graph fixes the sign but not the size, so the next sections derive the exact formula.

### Concrete-to-Abstract Model

#### Step 1: Grounded case, secant slopes of $\sin$ at $x=1$

Recall ch02.it01: the derivative at a point is the limit of secant slopes. So let us just compute the secant slopes of $\sin x$ at $x=1$ and watch where they settle. The last two columns anticipate the algebra to come. They are the two pieces you get from the angle-addition identity.

| $h$ | secant slope $\frac{\sin(1+h)-\sin 1}{h}$ | piece A: $\sin 1\cdot\frac{\cos h-1}{h}$ | piece B: $\cos 1\cdot\frac{\sin h}{h}$ |
| --- | --- | --- | --- |
| 0.1 | 0.49736 | −0.04204 | 0.53940 |
| 0.01 | 0.53609 | −0.00421 | 0.54029 |
| 0.001 | 0.53988 | −0.00042 | 0.54030 |
| settles toward | 0.54030 | 0 | 0.54030 |

Here $\sin 1\approx0.84147$ and $\cos 1\approx 0.54030$. The secant slopes creep up toward $\cos 1$. Piece A shrinks to 0 and piece B settles at $\cos 1$. The pattern to explain is: **A vanishes, B survives, and B equals "$\cos x$ times 1."**

#### Step 2: Structure, why the pieces appear

Here is the derivation map, followed by every step with its reason.

```mermaid
flowchart TD
  A["Difference quotient<br/>(sin(x+h) - sin x) / h"] --> B["Angle addition:<br/>sin(x+h) = sin x cos h + cos x sin h"]
  B --> C["Regroup into two pieces"]
  C --> D["Piece A: sin x * (cos h - 1)/h"]
  C --> E["Piece B: cos x * (sin h)/h"]
  D --> F["limit: sin x * 0 = 0"]
  E --> G["limit: cos x * 1 = cos x"]
  F --> H["d/dx sin x = cos x"]
  G --> H
```

**Derivation of $\frac{d}{dx}\sin x$:**

1. **Start from the definition.** $\displaystyle \frac{d}{dx}\sin x=\lim_{h\to0}\frac{\sin(x+h)-\sin x}{h}$.
2. **Expand with angle addition.** $\sin(x+h)=\sin x\cos h+\cos x\sin h$. This is the only identity that turns one awkward angle $x+h$ into pieces that depend on $x$ alone or on $h$ alone.
3. **Regroup.** The two terms containing $\sin x$ are $\sin x\cos h$ and $-\sin x$. Factor them together:

$$
\frac{\sin x\cos h+\cos x\sin h-\sin x}{h}=\sin x\cdot\frac{\cos h-1}{h}+\cos x\cdot\frac{\sin h}{h}.
$$

4. **Freeze $x$.** While $h\to0$, the number $x$ does not move, so $\sin x$ and $\cos x$ are fixed constants. By the constant-multiple and sum limit laws, they can wait outside the limits.
5. **Apply the two trig limits.**

$$
\sin x\cdot\underbrace{\lim_{h\to0}\frac{\cos h-1}{h}}_{0}+\cos x\cdot\underbrace{\lim_{h\to0}\frac{\sin h}{h}}_{1}=\cos x.
$$

$$
\boxed{\frac{d}{dx}\sin x=\cos x}
$$

The diagram's pieces A and B match the table's last two columns exactly.

#### Step 3: A second view, motion around the unit circle

Recall that $(\cos x,\sin x)$ is a point on the unit circle at arc length $x$ from $(1,0)$. As $x$ grows by $h$, the point travels an arc of length $h$. The chord it cuts is almost that arc, so the point's direction of motion is along the tangent, perpendicular to the radius.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 380 335" width="100%" style="max-width:440px" role="img">  
<title>(svg_diagram) Unit circle: point P = (cos x, sin x) and its direction of motion (-sin x, cos x)</title>  
<desc>A unit circle with a radius to P at angle x. An orange arrow tangent to the circle at P is split into a green leftward part of length sin x and a purple upward part of length cos x.</desc>  
<line x1="30" y1="150" x2="260" y2="150" stroke="currentColor" stroke-opacity="0.45" />  
<line x1="140" y1="30" x2="140" y2="262" stroke="currentColor" stroke-opacity="0.45" />  
<circle cx="140" cy="150" r="100" fill="none" stroke="currentColor" stroke-width="1.5" />  
<line x1="140" y1="150" x2="204.3" y2="73.4" stroke="`#3b82f6`" stroke-width="2" />  
<path d="M170,150 A30,30 0 0 0 159.3,127" fill="none" stroke="`#3b82f6`" stroke-width="1.5" />  
<text x="176" y="142" font-size="12" fill="currentColor">x</text>  
<circle cx="204.3" cy="73.4" r="4" fill="`#3b82f6`" />  
<text x="211" y="84" font-size="12" fill="currentColor">P</text>  
<text x="246" y="167" font-size="12" fill="currentColor">(1, 0)</text>  
<line x1="204.3" y1="73.4" x2="158.3" y2="34.8" stroke="`#f59e0b`" stroke-width="2.5" marker-end="url(#aO)" />  
<line x1="204.3" y1="73.4" x2="162" y2="73.4" stroke="`#10b981`" stroke-width="2" stroke-dasharray="5,3" marker-end="url(#aG)" />  
<line x1="158.3" y1="73.4" x2="158.3" y2="40" stroke="`#a855f7`" stroke-width="2" stroke-dasharray="5,3" marker-end="url(#aP)" />  
<text x="20" y="278" font-size="12" fill="`#3b82f6`">Blue: P = (cos x, sin x), arc length x</text>  
<text x="20" y="296" font-size="12" fill="`#f59e0b`">Orange: direction of motion = (−sin x, cos x)</text>  
<text x="20" y="314" font-size="12" fill="`#10b981`">Green (x-part, points left): d/dx cos x = −sin x</text>  
<text x="20" y="332" font-size="12" fill="`#a855f7`">Purple (y-part, points up): d/dx sin x = cos x</text>  
</svg>

Two checks confirm the picture is consistent with the algebra. First, $(-\sin x,\cos x)\cdot(\cos x,\sin x)=0$, so the motion is perpendicular to the radius, as it must be. Second, its length is $\sqrt{\sin^2x+\cos^2x}=1$, so the point moves at unit speed, matching arc length equal to $x$.

#### Step 4: The invariant

> **Invariant (radians).** $\frac{d}{dx}\sin x=\cos x$ and $\frac{d}{dx}\cos x=-\sin x$. Equivalently, each derivative is the original function slid a quarter-turn: $\cos x=\sin(x+\tfrac{\pi}{2})$ and $-\sin x=\cos(x+\tfrac{\pi}{2})$. Replacing $x$ by $x+\pi/2$ slides a graph left by $\pi/2$.

### Worked → Faded Practice + Misconception Repair

#### Worked Example 1: $\frac{d}{dx}\cos x$

1. **Definition:** $\displaystyle\lim_{h\to0}\frac{\cos(x+h)-\cos x}{h}$.
2. **Expand:** $\cos(x+h)=\cos x\cos h-\sin x\sin h$. This is the cosine version of the identity from composing rotations.
3. **Regroup the two $\cos x$ terms:**

$$
\frac{\cos x\cos h-\sin x\sin h-\cos x}{h}=\cos x\cdot\frac{\cos h-1}{h}-\sin x\cdot\frac{\sin h}{h}.
$$

4. **Take limits** with $x$ frozen: $\cos x\cdot 0-\sin x\cdot 1=-\sin x$.

$$
\boxed{\frac{d}{dx}\cos x=-\sin x}
$$

5. **Independent check.** By angle addition, $\sin(x+\tfrac\pi2)=\sin x\cdot0+\cos x\cdot1=\cos x$. So $\cos x$ is $\sin$ of the inner layer $x+\tfrac\pi2$. The chain rule gives $\cos(x+\tfrac\pi2)\cdot 1$, and the same identity gives $\cos(x+\tfrac\pi2)=\cos x\cdot0-\sin x\cdot1=-\sin x$. ✓

#### Worked Example 2: $\frac{d}{dx}\tan x$

First a pre-training note. The **tangent function** is defined by $\tan x=\dfrac{\sin x}{\cos x}$. It is undefined wherever $\cos x=0$, namely $x=\tfrac\pi2+k\pi$ for whole numbers $k$.

1. **Match the quotient rule.** Take $f=\sin x$ and $g=\cos x$. Then $f'=\cos x$ and $g'=-\sin x$, from the results above.
2. **Plug in** $\dfrac{f'g-fg'}{g^2}$:

$$
\frac{\cos x\cdot\cos x-\sin x\cdot(-\sin x)}{\cos^2x}=\frac{\cos^2x+\sin^2x}{\cos^2x}.
$$

3. **Collapse the numerator** with the Pythagorean identity $\sin^2x+\cos^2x=1$.

$$
\boxed{\frac{d}{dx}\tan x=\frac{1}{\cos^2x}}\qquad\text{valid wherever }\cos x\neq0.
$$

Many books write $\frac1{\cos^2x}$ as $\sec^2x$ ("secant squared"). That is only a name for the same expression.

4. **Sanity checks.** At $x=0$, $\frac1{\cos^20}=1$, matching $\tan h\approx h$. At $x=\pi/4$, $\cos^2(\pi/4)=\tfrac12$, so the slope is 2. Numerically, $\tan(0.8)\approx1.0296$ and $\tan(\pi/4)=1$ over a run of $\approx0.0146$ gives a secant slope of $\approx2.03$ ✓.

#### Worked Example 3: Chain rule with a trig layer, $\frac{d}{dx}\sin(3x^2)$

1. **Label the layers** (inside-out, as in composition):

| Layer | Formula | Its own rate |
| --- | --- | --- |
| inner | $u=3x^2$ | $\frac{du}{dx}=6x$ |
| outer | $\sin u$ | $\frac{d}{du}\sin u=\cos u$ |

2. **Multiply the rates along the pipeline:** $\cos(u)\cdot 6x$.
3. **Substitute $u$ back** so the answer is in terms of $x$ again:

$$
\boxed{\frac{d}{dx}\sin(3x^2)=6x\cos(3x^2)}
$$

4. **Numeric check at $x=1$.** The formula gives $6\cos3\approx-5.940$. The secant slope with $h=0.001$ is $\frac{\sin(3.006003)-\sin3}{0.001}\approx-5.945$ ✓.

#### Misconception repair

> [!warning] Misconception 1: "$\frac{d}{dx}\cos x=+\sin x$"  
> **Test it.** At $x=\pi/2$ the formula predicts slope $\sin(\pi/2)=+1$. Compute the actual secant slope with $h=0.1$: $\cos(\tfrac\pi2+0.1)=-\sin0.1\approx-0.0998$, and $\cos\tfrac\pi2=0$, so the slope is $\frac{-0.0998-0}{0.1}\approx-0.998$. The sign is wrong, so the claim is refuted by a single counterexample.  
> **Repair.** In Worked Example 1, the term $-\sin x\cdot\frac{\sin h}{h}$ carries the minus sign. It comes from the minus in $\cos(x+h)=\cos x\cos h-\sin x\sin h$. Cosine "loses" ground as the angle grows from 0 to $\pi$, so its derivative is $-\sin x$.

> [!warning] Misconception 2: "$\frac{d}{dx}\sin(3x)=\cos(3x)$"  
> **Test it.** Near $x=0$, $\sin(3x)\approx3x$, so the true slope at 0 is 3. The claim gives $\cos0=1$. Numerically, $\frac{\sin(0.03)-0}{0.01}=2.99955\approx3$, not 1.  
> **Repair.** The rule "$\sin\to\cos$" handles only the outer layer. The inner layer $u=3x$ has its own rate $3$, and rates multiply: $\frac{d}{dx}\sin(3x)=3\cos(3x)$. Every chain-rule answer needs the inner derivative as a factor.

#### Boundary condition: radians only

The limit $\frac{\sin h}{h}\to1$ depends on measuring $h$ as arc length on the unit circle (radians). In degrees, $x^\circ$ means the radian angle $u=\frac{\pi x}{180}$, so the chain rule gives:

$$
\frac{d}{dx}\sin\!\left(\frac{\pi x}{180}\right)=\frac{\pi}{180}\cos\!\left(\frac{\pi x}{180}\right).
$$

Check at $x=0$: the slope should be $\frac{\pi}{180}\approx0.017453$. Directly, $\sin(1^\circ)/1\approx0.017452$ ✓. Degrees therefore add a stray factor $\pi/180$ to every derivative. Calculus uses radians because that is the unit that makes the constant equal to 1.

#### Faded practice

> [!question] Faded Step: differentiate $\tan(2x)$  
> Fill in each blank, then check.
>
> 1. Inner layer: $u=\underline{\ \ \ }$, with $\frac{du}{dx}=\underline{\ \ \ }$.
> 2. Outer layer: $\tan u$, with $\frac{d}{du}\tan u=\underline{\ \ \ }$.
> 3. Multiply the rates and substitute $u$ back: $\frac{d}{dx}\tan(2x)=\underline{\ \ \ }$.
> 4. At which $x$ values near $0$ does this derivative fail to exist?

> [!check]- Answer & Why
>
> 1. $u=2x$ and $\frac{du}{dx}=2$.
> 2. $\frac{d}{du}\tan u=\frac{1}{\cos^2u}$, from Worked Example 2.
> 3. $\dfrac{d}{dx}\tan(2x)=\dfrac{1}{\cos^2(2x)}\cdot2=\dfrac{2}{\cos^2(2x)}$. The inner rate 2 stays as a factor, exactly as the 3 did in $\sin(3x)$.
> 4. It fails where $\cos(2x)=0$, that is $2x=\pm\tfrac\pi2$, so $x=\pm\tfrac\pi4,\dots$ At those points $\tan(2x)$ itself is undefined, so there is no tangent line to measure.

#### Bridge to many inputs (preview)

Physics and machine learning use functions with several inputs. The move you need is simple: **freeze every input except one, treat the frozen ones as constants, and apply today's chain rule.** Later units give this a name (partial derivative, written with a curly $\partial$) and collect the results into a list called the gradient.

Take a travelling wave $h(x,t)=\sin(kx-\omega t)$, the Physics 02 model, where $k$ and $\omega$ are fixed constants. Freezing $t$, the inner layer is $kx-\omega t$ with rate $k$ in $x$. Freezing $x$, the inner rate is $-\omega$ in $t$. So the rates are $k\cos(kx-\omega t)$ and $-\omega\cos(kx-\omega t)$.

For a machine-learning "sine unit" $f(w,b)=\sin(wx+b)$, where the data value $x$ is fixed, the rates are $x\cos(wx+b)$ in $w$ and $\cos(wx+b)$ in $b$. This pair is the information that training methods use to nudge $w$ and $b$. The tool is the same chain rule you just practiced, with one layer's inner rate selected by which input you vary.

### Exit Check (Production & Transfer)

> [!question] Exit 1: Causal explanation  
> In the derivation of $\frac{d}{dx}\sin x$, (a) why are $\sin x$ and $\cos x$ allowed to sit outside the limits, and (b) why does the result become $\frac{\pi}{180}\cos x$ if $x$ and $h$ are measured in degrees?

> [!check]- Answer & Why  
> (a) The limit lets only $h$ move. The number $x$ is fixed for the whole limit, so $\sin x$ and $\cos x$ are constants, and the constant-multiple limit law lets constants pass outside.  
> (b) The two trig limits require $h$ in radians, where arc length equals angle. In degrees, $\frac{\sin(h^\circ)}{h}\to\frac{\pi}{180}$ and $\frac{\cos(h^\circ)-1}{h}\to0$. The cosine-term limit is no longer 1 but $\frac\pi{180}\approx0.01745$, which scales the whole answer. Equivalently, $x^\circ=\frac{\pi x}{180}$ is an inner layer with rate $\frac\pi{180}$.

> [!question] Exit 2: Novel application with units  
> A point oscillates along a line with position $s(t)=0.3\sin(4t)$ meters, where $t$ is in seconds and $4t$ is an angle in radians.  
> (a) Find $\frac{ds}{dt}$ and give its units.  
> (b) Evaluate it at $t=0$ and at $t=\frac{\pi}{8}$.  
> (c) Then differentiate $x^2\cos x$ by hand.

> [!check]- Answer & Why  
> (a) The inner layer is $u=4t$ with rate $4$, and the outer layer is $0.3\sin u$ with rate $0.3\cos u$. Multiplying gives $\frac{ds}{dt}=1.2\cos(4t)$ in m/s. The 4 carries units of 1/s, so that $4t$ is a pure angle.  
> (b) At $t=0$, the speed is $1.2\cos0=1.2$ m/s. At $t=\frac\pi8$, $4t=\frac\pi2$ and $\cos\frac\pi2=0$, so the rate is $0$ m/s.  
> (c) By the product rule with $f=x^2$ and $g=\cos x$: $f'g+fg'=2x\cos x+x^2(-\sin x)=2x\cos x-x^2\sin x$. The minus sign comes from $\frac{d}{dx}\cos x=-\sin x$.

> [!question] Exit 3: Transfer to two inputs  
> Let $h(x,t)=\sin(3x-2t)$. Freeze $t$ and find the rate of change in $x$. Then freeze $x$ and find the rate in $t$. Explain, using the layer rates, why the two answers have different constant factors.

> [!check]- Answer & Why  
> Freezing $t$: the inner layer is $3x-2t$. Its rate in $x$ is $3$, because $-2t$ is a constant and contributes 0. So the rate is $3\cos(3x-2t)$. Freezing $x$: the inner rate in $t$ is $-2$, so the rate is $-2\cos(3x-2t)$.  
> The outer layer $\sin u\to\cos u$ is the same in both cases. The constant factors differ only because each input enters the inner layer with a different coefficient, $3$ and $-2$. Later units call the pair $\big(3\cos(3x-2t),\,-2\cos(3x-2t)\big)$ the gradient.

### Retention Anchors

**Core primitives**

- $\dfrac{d}{dx}\sin x=\cos x$
- $\dfrac{d}{dx}\cos x=-\sin x$
- $\dfrac{d}{dx}\tan x=\dfrac{1}{\cos^2x}$, where $\cos x\neq0$
- Chain rule with a trig layer: $\dfrac{d}{dx}\sin(u)=\cos(u)\cdot u'$, and similarly for $\cos$ and $\tan$. Always multiply by the inner derivative $u'$.

**Causal edges**

- Angle addition splits the difference quotient into $\sin x\cdot\frac{\cos h-1}{h}+\cos x\cdot\frac{\sin h}{h}$.
- The first limit is 0, so that piece vanishes. The second limit is 1, so $\cos x$ survives.
- The minus sign in $\cos(x+h)=\cos x\cos h-\sin x\sin h$ is the reason $\frac{d}{dx}\cos x=-\sin x$.
- The Pythagorean identity collapses the quotient-rule numerator for $\tan x$ to 1.
- Each layer contributes its own rate, and the rates multiply. So $\sin(3x)$ picks up a factor of 3 and $\sin(3x^2)$ picks up $6x$.
- Many-input functions: freeze the other inputs, treat them as constants, and apply the same layer rates.

**Boundary conditions**

- **Radians only.** In degrees, an extra factor $\frac{\pi}{180}$ appears.
- $\tan x$ and its derivative exist only where $\cos x\neq0$, that is $x\neq\tfrac\pi2+k\pi$.
- The "sin → cos" swap handles the outer layer only, never the inner one.
- The unit-circle picture is a consistency check on the limit derivation. It is not a replacement for it.
