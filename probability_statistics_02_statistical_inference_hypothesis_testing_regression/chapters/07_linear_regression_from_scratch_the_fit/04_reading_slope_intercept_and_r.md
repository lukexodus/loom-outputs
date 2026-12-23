## Reading Slope, Intercept and R²

### Advance Organizer

**Position.** Chapter 7 (Linear Regression from Scratch: The Fit), unit 50 of 59. You can already find the best line. This unit is about what you may **say** once you have it.

**Refresher (ch07.it03).** Least squares picks the fitted values closest to the observed $y$ values by projecting $y$ onto the columns of ones and $x$, which leaves residuals at right angles to both columns.

**Problem solved.** A computer prints `intercept = -74, slope = 4, R² = 0.914`. Each number invites an overclaim.

| Term | Plain meaning |
| --- | --- |
| $x$ | The input used to predict |
| $y$ | The outcome being predicted |
| $\hat y$ ("y-hat") | The line's predicted $y$: $\hat y = a + bx$ |
| $a$, $b$ | Intercept and slope |
| Residual | Observed minus predicted, $y - \hat y$ |
| SSE | Sum of squared errors: all residuals squared, then added |
| Observed range | From the smallest to the largest $x$ in the data |

> [!question] Entry Prediction  
> A sari-sari store records the temperature ($x$, °C) and cold drinks sold ($y$, bottles) on five afternoons, all between 28 and 34 °C. The fitted line is $\hat y = -74 + 4x$. Write down your answers before reading on.
>
> 1. What does the 4 tell you?
> 2. What does the −74 tell you?
> 3. How many bottles will sell at 10 °C?

> [!check]- Answer & Why
>
> 1. Afternoons 1 °C warmer have a **predicted** sales figure 4 bottles higher. This compares afternoons. It does not show what forcing the temperature up would do.
> 2. It is the line's height at $x = 0$. Here that means −74 bottles at 0 °C, which is impossible and far from any observed temperature. It positions the line but describes no real afternoon.
> 3. These data cannot say. The arithmetic gives $-74 + 4(10) = -34$, but 10 °C is far outside 28–34 °C.

### Concrete-to-Abstract Model

#### The grounded case

| $x$ (°C) | $y$ (bottles) | $\hat y = -74+4x$ | Residual |
| --- | --- | --- | --- |
| 28 | 40 | 38 | 2 |
| 30 | 43 | 46 | −3 |
| 31 | 52 | 50 | 2 |
| 32 | 51 | 54 | −3 |
| 34 | 64 | 62 | 2 |

The means are $\bar x = 31$ and $\bar y = 50$, and SSE $= 4+9+4+9+4 = 30$.

#### The picture

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 640 400" width="100%" role="img" font-family="sans-serif">  
<title>Fitted line, observed range and extrapolation (svg_diagram)</title>  
<rect x="0" y="0" width="640" height="400" fill="`#ffffff`" />  
<rect x="197.5" y="30" width="206.25" height="320" fill="`#e8f1fb`" />  
<text x="320" y="19" font-size="14" text-anchor="middle" fill="`#111111`">Fit: ŷ = −74 + 4x (svg_diagram)</text>  
<line x1="60" y1="350" x2="610" y2="350" stroke="`#333333`" />  
<line x1="60" y1="30" x2="60" y2="350" stroke="`#333333`" />  
<line x1="60" y1="212.9" x2="610" y2="212.9" stroke="`#888888`" stroke-dasharray="3 4" />  
<text x="606" y="206" font-size="13" text-anchor="end" fill="`#555555`">mean of y = 50</text>  
<line x1="60" y1="340.9" x2="197.5" y2="267.7" stroke="`#c0392b`" stroke-width="2" stroke-dasharray="7 5" />  
<line x1="197.5" y1="267.7" x2="403.75" y2="158" stroke="`#1f5fa8`" stroke-width="3" />  
<line x1="403.75" y1="158" x2="610" y2="48.3" stroke="`#c0392b`" stroke-width="2" stroke-dasharray="7 5" />  
<g stroke="`#111111`" stroke-width="1.5">  
<line x1="197.5" y1="258.6" x2="197.5" y2="267.7" />  
<line x1="266.25" y1="244.9" x2="266.25" y2="231.1" />  
<line x1="300.6" y1="203.7" x2="300.6" y2="212.9" />  
<line x1="335" y1="208.3" x2="335" y2="194.6" />  
<line x1="403.75" y1="148.9" x2="403.75" y2="158" />  
</g>  
<g fill="`#111111`">  
<circle cx="197.5" cy="258.6" r="5" />  
<circle cx="266.25" cy="244.9" r="5" />  
<circle cx="300.6" cy="203.7" r="5" />  
<circle cx="335" cy="208.3" r="5" />  
<circle cx="403.75" cy="148.9" r="5" />  
</g>  
<g font-size="13" fill="`#111111`" text-anchor="middle">  
<text x="300" y="48">observed range 28–34 °C</text>  
<text x="128" y="60" fill="`#c0392b`">extrapolation</text>  
<text x="500" y="60" fill="`#c0392b`">extrapolation</text>  
<text x="60" y="368">24</text>  
<text x="197.5" y="368">28</text>  
<text x="300.6" y="368">31</text>  
<text x="403.75" y="368">34</text>  
<text x="610" y="368">40</text>  
<text x="335" y="390">afternoon temperature x (°C)</text>  
<text x="42" y="354">20</text>  
<text x="42" y="217">50</text>  
<text x="42" y="80">80</text>  
<text x="18" y="190" transform="rotate(-90 18 190)">bottles sold y</text>  
</g>  
</svg>

#### Slope as a predicted difference

Compare two temperatures 1 °C apart: $\hat y(30) = 46$ and $\hat y(31) = 50$. The difference is 4, wherever you start on the line. For a gap of any size $\Delta x$ ("change in $x$"):

$$
\hat y(x+\Delta x) - \hat y(x) = b\,\Delta x
$$

**Units:** $b$ is measured in **$y$ units per one $x$ unit**, here bottles per °C.

**Sentence frame:** "In these data, a temperature 1 °C higher is **associated with** 4 more bottles sold, as predicted by the line."

Correlation (ch07.it01) has no units. Slope does, so changing units changes the number.

> [!question] Quick check  
> You record temperature in °F instead, where a 1 °C gap equals a 1.8 °F gap. What happens to the slope and to the strength of the pattern?

> [!check]- Answer & Why  
> The slope becomes $4 / 1.8 \approx 2.22$ bottles per °F, because each °F is a smaller step. The points keep the same pattern, so the correlation and R² do not change. A bigger slope number does not mean a stronger relationship.

#### The intercept

$a = \hat y$ when $x = 0$. Before interpreting it, ask two questions:

1. Is $x = 0$ physically possible?
2. Is 0 inside, or very near, the observed range?

If either answer is no, do not treat $a$ as a finding. To get a readable intercept, **center** $x$ by measuring it from its mean:

$$
\hat y = 50 + 4(x - 31)
$$

It is the same line with the same slope. The new intercept, 50, is the predicted sales at 31 °C.

#### Extrapolation

**Extrapolation** means using the line at an $x$ outside the observed range.

| $x$ | $\hat y$ | Status |
| --- | --- | --- |
| 33 | 58 | Inside the range: the data surround it |
| 40 | 86 | Outside: assumes the straight pattern continues |
| 10 | −34 | Outside: impossible result |

An impossible answer exposes a bad extrapolation, but a plausible-looking one is **not** thereby safe. The data contain no afternoons at 40 °C, so they cannot show what happens there. Supporting that prediction needs extra evidence, such as new data at those temperatures.

#### R²: variance accounted for

Compare two ways of guessing sales:

| Guessing rule | Uses temperature? | Total squared error |
| --- | --- | --- |
| Always guess $\bar y = 50$ | No | $100+49+4+1+196 = 350$ |
| Guess $-74+4x$ | Yes | $30$ |

The first total is called **SST** (total sum of squares). The line removes $350 - 30 = 320$ of it. The **coefficient of determination**, $R^2$, is the fraction removed:

$$
R^2 = 1 - \frac{\text{SSE}}{\text{SST}} = 1 - \frac{30}{350} \approx 0.914
$$

**Why it is a fraction of variance.** The centered $y$ values split into two perpendicular vectors: the fitted values minus $\bar y$, and the residuals. Pythagoras therefore gives:

$$
\underbrace{350}_{\text{total}} = \underbrace{320}_{\text{line}} + \underbrace{30}_{\text{residuals}}
$$

Dividing by $n = 5$ gives variances: $70 = 64 + 6$, and $64/70 \approx 0.914$.

**Read it as:** "The line on temperature accounts for about 91% of the variance in sales **in these data**." For a least-squares straight line with an intercept, $0 \le R^2 \le 1$ and $R^2 = r^2$, so here $r \approx +0.956$.

### Worked → Faded Practice + Misconception Repair

#### Worked example: typing practice

Five students report weekly practice hours ($x$) and typing speed in words per minute, wpm ($y$).

| $x$ | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| $y$ | 30 | 27 | 40 | 39 | 54 |

The fit is $\hat y = 20 + 6x$, with SSE $= 86$ and SST $= 446$.

| Step | Reading | Why |
| --- | --- | --- |
| 1. Range | $x$ runs from 1 to 5 hours | It limits every later claim |
| 2. Slope | Students practising 1 more hour a week have a predicted speed 6 wpm higher | Compares different students, with units |
| 3. Intercept | 20 wpm at 0 hours | 0 is possible but unobserved, so this is extrapolation |
| 4. R² | $1 - 86/446 \approx 0.81$ | The line accounts for about 81% of the variance in speed |
| 5. Design (ch05.it03) | Hours were not randomly assigned | No causal claim; keen or experienced students may practise more |
| 6. Sample (ch05.it03) | Students were not randomly sampled | Describe these five, not all students |

#### Faded practice: phone batteries

> [!question] Complete the reading  
> Five used phones aged 6 to 30 months: $x$ is age in months, $y$ is screen hours per charge. The fit is $\hat y = 12.6 - 0.2x$, with SSE $= 0.16$ and SST $= 14.56$.
>
> 1. Slope sentence: "Phones one month older ______."
> 2. Is the intercept an observed finding? ______
> 3. $R^2 =$ ______, meaning ______.
> 4. Predict at 72 months, or explain why not: ______

> [!check]- Answer & Why
>
> 1. "...have a predicted screen time 0.2 hours (12 minutes) **lower** per charge." The negative sign gives the direction. These are different phones, so this is an association.
> 2. No. A 0-month phone exists, but none was observed. The 12.6 hours is an extrapolation.
> 3. $1 - 0.16/14.56 \approx 0.989$: the line on age accounts for about 99% of the variance in screen time among these five phones.
> 4. Do not predict. 72 is far beyond 30, and the line gives $12.6 - 14.4 = -1.8$ hours. A very high R² did not protect against this.

#### Misconception 1: "The slope says what y will do if I change x"

**Test it by simulation.** In this made-up world, electric fans have **no effect** on drink sales. Temperature drives both.

```python
import random

def slope(x, y):
    mx, my = sum(x) / len(x), sum(y) / len(y)
    top, bottom = 0, 0
    for i in range(len(x)):
        top += (x[i] - mx) * (y[i] - my)
        bottom += (x[i] - mx) ** 2
    return top / bottom

random.seed(7)

temp, fans, drinks = [], [], []
for day in range(1000):
    t = random.uniform(28, 34)
    temp.append(t)
    fans.append(2 * t - 50 + random.gauss(0, 1))    # weather sets fans
    drinks.append(4 * t - 74 + random.gauss(0, 3))  # fans absent here
print("slope when weather drives fans:", round(slope(fans, drinks), 2))

set_fans, new_drinks = [], []
for day in range(1000):
    set_fans.append(random.uniform(6, 18))          # chance sets fans
    new_drinks.append(4 * temp[day] - 74 + random.gauss(0, 3))
print("slope when chance sets fans:  ", round(slope(set_fans, new_drinks), 2))
```

```text
slope when weather drives fans: 1.83
slope when chance sets fans:   -0.13
```

```mermaid
flowchart LR
  subgraph O["Observed days"]
    T1["Temperature"] --> F1["Fans running"]
    T1 --> D1["Drinks sold"]
  end
  subgraph E["Random assignment"]
    C["Chance"] --> F2["Fans running"]
    T2["Temperature"] --> D2["Drinks sold"]
  end
```

**Repair.** The slope of 1.83 is a real association and useful for prediction while the same process continues: many fans signal a hot day. It is not the effect of switching on a fan. When chance sets the fans, their link to temperature is broken and the slope falls close to zero (the leftover −0.13 comes from the random draws). A "change $x$" claim needs random assignment, or a separate, defended argument that rules out confounding.

#### Misconception 2: "A high R² proves the model is right"

Here **model** means the straight-line description. Take idealized, made-up braking distances that follow $\text{distance} = \text{speed}^2/200$ exactly, which is a curve.

| Speed (km/h) | 10 | 20 | 30 | 40 | 50 |
| --- | --- | --- | --- | --- | --- |
| Distance (m) | 0.5 | 2 | 4.5 | 8 | 12.5 |
| Line $-3.5 + 0.3x$ | −0.5 | 2.5 | 5.5 | 8.5 | 11.5 |

- $R^2 = 1 - 3.5/93.5 \approx 0.96$, yet the true shape is not a line.
- The scatterplot bends: the line is too low at both ends and too high in the middle.
- **Inside** the observed range, at 10 km/h, it predicts a negative distance.
- **Outside**, at 100 km/h, it predicts 26.5 m while the rule gives 50 m.

**Repair.** R² measures how much the line improves on guessing the mean. It does not check the shape, the cause or the future. Always look at the scatterplot.

Two more traps:

- Any two points with different $x$ and different $y$ give $R^2 = 1$, because a line passes through both.
- R² is not a p-value. If you try 30 different $x$ variables and report only the largest R², selection flatters it (winner's curse). Report how many you tried.

### Exit Check (Production & Transfer)

Answer without looking back.

> [!question] 1. Causal explanation  
> Why can a positive slope appear both when $x$ affects $y$ and when it does not? What feature of data collection helps separate the cases?

> [!check]- Answer & Why  
> The slope only summarizes how $x$ and $y$ vary **together**. That happens if $x$ affects $y$, if $y$ affects $x$, or if a third variable affects both. (Chance or the way cases were selected can also produce it.) Random assignment of $x$ makes chance, rather than a confounder, decide each case's $x$, so systematic differences in $y$ can be credited to $x$, apart from chance variation.

> [!question] 2. Novel application  
> Records from 30 schools give $\hat y = 61 + 1.5x$ with $R^2 = 0.36$. Here $x$ is library books per student (observed 2 to 12) and $y$ is the school's average reading score out of 100. A principal says: "Buying 20 more books per student will raise our score by 30 points. But R² shows this works for only 36% of students."
>
> 1. Write a correct slope sentence.
> 2. Can you interpret the intercept?
> 3. What is $r$?
> 4. Find every error in the principal's claim.
> 5. What study would support a causal claim?

> [!check]- Answer & Why
>
> 1. "Among these schools, one more book per student is associated with a predicted average score 1.5 points higher." The unit compared is schools, not individual students.
> 2. 61 is the predicted score with no books. Zero is below the observed minimum of 2, so it is an extrapolation.
> 3. $r = +\sqrt{0.36} = +0.6$, taking the sign of the slope.
> 4. **Causal error:** an observed slope is not the effect of buying books; school funding could raise both books and scores. **Extrapolation:** adding 20 puts any school at 22 or more, beyond 12. A school now at 8 would be predicted $61 + 1.5(28) = 103$, which exceeds the maximum score. **R² error:** 0.36 is the share of variance in school averages accounted for by the line, not the share of students helped.
> 5. Randomly assign which schools receive extra books, using amounts you want to learn about, choose the primary outcome in advance, and compare scores. To generalize to a wider set of schools, also sample them randomly from that set.

### Retention Anchors

| Primitive | Say this | Do not say this |
| --- | --- | --- |
| Slope $b$ | "1 unit higher $x$ is associated with $b$ units difference in predicted $y$" | "Raising $x$ will change $y$ by $b$" |
| Intercept $a$ | "Predicted $y$ at $x = 0$, if 0 is sensible and observed" | "The starting value," by default |
| R² | "Share of variance in $y$ accounted for by the line, in these data" | "Probability the model is right" |

**Causal edges**

- Confounder → affects both $x$ and $y$ → slope without any effect of $x$.
- Random assignment → breaks the confounder's link to $x$ → supports a causal reading.
- Smaller SSE relative to SST → larger R².
- Changing the units of $x$ → changes $b$, not R².

**Boundary conditions**

- Inside the observed range is necessary caution, not a guarantee: the braking line fails there too.
- Outside the range, the data alone do not support a prediction.
- Slope needs at least two different $x$ values. R² also needs $y$ to vary (SST $> 0$).
- These readings describe a straight line fitted to the data in hand. Generalizing needs a defensible sampling process.
