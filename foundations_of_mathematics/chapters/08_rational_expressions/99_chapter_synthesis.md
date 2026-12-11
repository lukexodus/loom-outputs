## Chapter 8 Synthesis: Rational Expressions

This chapter has one idea running through it. **A denominator can never be $0$.** That one rule explains excluded values, why we factor before cancelling, why restrictions travel with an answer, and why some solutions of rational equations must be thrown out.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Denominator = 0 means not a number"] --> B["Excluded values"]
    B --> C["List excluded values BEFORE cancelling"]
    D["Only factors can cancel, so factor first"] --> E["Cancel common factors"]
    C --> E
    E --> F["Simplified form WITH its restrictions"]
    F --> G["Multiply or divide: factor, cancel, flip the divisor"]
    F --> H["Add or subtract: factor denominators, build LCD"]
    G --> I["One rational expression, restrictions kept"]
    H --> I
    I --> J["Rational equation"]
    J --> K["Multiply both sides by LCD to clear fractions"]
    K --> L["Candidates"]
    K -.-> M["LCD can be 0 at an excluded value, so this step may not be reversible"]
    B --> N["Compare each candidate to the excluded values"]
    L --> N
    M --> N
    N -->|"candidate is excluded"| O["Extraneous: reject"]
    N -->|"candidate is allowed"| P["Genuine solution: confirm in original equation"]
```

**How to read it:** the top branch (A to F) is *simplifying*, the middle branch (G to I) is *arithmetic*, and the bottom branch (J to P) is *equations*. The excluded values from the top are reused at the bottom to decide which candidates survive.

### Side-by-Side Discrimination Table

| Pair | Use A when... | Use B when... | Failure mode |
| --- | --- | --- | --- |
| **Factor vs term** | A piece sits below a $\times$ (it is a factor). It *can* cancel. | A piece sits below a $+$ (it is a term). It *cannot* cancel alone. | Writing $\frac{x+3}{3}=x$. At $x=3$ the left side is $2$, not $3$. |
| **Zero of numerator vs zero of denominator** | Numerator is $0$: the whole fraction is $0$, which is fine. $x$ is *not* restricted. | Denominator is $0$: the expression is undefined. $x$ is *excluded*. | Excluding values just because the top becomes $0$. |
| **Simplifying (expression) vs solving (equation)** | There is no "$=$" to solve. Goal: an equivalent shorter form, with exclusions listed. | There is an "$=$" with an unknown. Goal: the values of $x$ that make it true. | Dropping the exclusions after cancelling, or "solving" an expression. |
| **Multiply/divide vs add/subtract** | Multiplying or dividing: factor and cancel. No common denominator is needed. For $\div$, flip the divisor and record that it is nonzero. | Adding or subtracting: factor the denominators and build the LCD. Denominators must match first. | Adding tops and bottoms separately: $\frac1x+\frac1y\neq\frac1{x+y}$. |
| **Cancelling vs clearing denominators** | Cancelling works inside *one expression*, using a common factor of the whole top and whole bottom. | Clearing works on an *equation*, by multiplying *both sides* by the LCD. | Using the LCD to "clear" an expression that has no equation, which changes its value. |
| **Genuine vs extraneous solution** | The candidate is *not* an excluded value, and it works in the original equation. Keep it. | The candidate *is* an excluded value, so the original equation is undefined there. Reject it. | Skipping the check and reporting every candidate. |

### Interleaved Practice Set

> [!question] **Problem 1: Simplify and test**  
> Simplify $\dfrac{x^2-9}{x^2+x-6}$ and state every excluded value. Then evaluate the original expression and your simplified form at $x=-3$. What does the result tell you?

> [!check]- Answer & Why  
> Factor first: $\dfrac{(x-3)(x+3)}{(x+3)(x-2)}$.  
> Excluded values come from the denominator, listed *before* cancelling: $x\neq-3$ and $x\neq2$.  
> Cancel the common factor $(x+3)$: $\dfrac{x-3}{x-2}$, with $x\neq-3,\,2$.  
> At $x=-3$ the original is $\dfrac{0}{0}$, which is undefined. The simplified form gives $\dfrac{-6}{-5}=\dfrac65$. The two forms agree only on allowed values, so the restriction $x\neq-3$ must stay with the answer even though the factor $(x+3)$ cancelled.

> [!question] **Problem 2: Divide**  
> Compute $\dfrac{x^2-4}{x+5}\div\dfrac{x-2}{x^2-25}$ and list all excluded values.

> [!check]- Answer & Why  
> Record exclusions first. Denominators: $x+5\neq0$ gives $x\neq-5$, and $x^2-25\neq0$ gives $x\neq\pm5$. The divisor $\frac{x-2}{x^2-25}$ must be nonzero, so $x\neq2$. Excluded: $x=-5,\,5,\,2$.  
> Flip the divisor and factor: $\dfrac{(x-2)(x+2)}{x+5}\cdot\dfrac{(x-5)(x+5)}{x-2}$.  
> Cancel $(x-2)$ and $(x+5)$: the result is $(x+2)(x-5)$, with $x\neq-5,\,5,\,2$.  
> The final answer looks like a plain polynomial, but the exclusions still travel with it. Dividing by a fraction is only allowed when that fraction is not $0$, which is where $x\neq2$ comes from.

> [!question] **Problem 3: Subtract**  
> Simplify $\dfrac{2}{x-1}-\dfrac{x+1}{x^2-1}$ and state the excluded values.

> [!check]- Answer & Why  
> Factor the denominator: $x^2-1=(x-1)(x+1)$. The LCD is $(x-1)(x+1)$, so $x\neq1,\,-1$.  
> Rewrite the first fraction: $\dfrac{2(x+1)}{(x-1)(x+1)}-\dfrac{x+1}{(x-1)(x+1)}$.  
> Subtract with parentheses around the second numerator: $\dfrac{2x+2-(x+1)}{(x-1)(x+1)}=\dfrac{x+1}{(x-1)(x+1)}$.  
> Cancel $(x+1)$: $\dfrac{1}{x-1}$, with $x\neq1,\,-1$.  
> Without the parentheses you would get $2x+2-x+1=x+3$, a sign error. Also notice that $x\neq-1$ is easy to lose here, because the simplified form only shows $x-1$.

> [!question] **Problem 4: Solve**  
> Solve $\dfrac{x^2}{x-2}=\dfrac{4}{x-2}+3$. List the excluded value first, then check each candidate.

> [!check]- Answer & Why  
> Excluded value: $x\neq2$.  
> Multiply both sides by the LCD, $(x-2)$: $x^2=4+3(x-2)$, so $x^2=3x-2$, so $x^2-3x+2=0$.  
> Factor: $(x-1)(x-2)=0$, so the candidates are $x=1$ and $x=2$.  
> $x=2$ is an excluded value, so it is **extraneous**. Reject it.  
> $x=1$ is allowed. Check in the original: left side $\frac{1}{-1}=-1$, right side $\frac{4}{-1}+3=-1$. ✓  
> The only solution is $x=1$. Here the cleared equation had two answers, but only one survives the original equation.

### Novel Transfer Challenge

> [!question] **Two pipes filling a tank**  
> Pipe A alone fills a tank in $x$ hours. Pipe B alone takes $6$ hours longer than A. Working together, they fill the tank in $4$ hours.  
> **Hint:** a pipe that fills a tank in $t$ hours does $\frac1t$ of the tank each hour, and the two rates add.  
> (a) Write the equation and list the excluded values.  
> (b) Solve it. Check each candidate in the original equation.  
> (c) Which candidates make sense as a time in hours? Is any candidate *extraneous* in this chapter's sense?

> [!check]- Answer & Why  
> (a) Pipe B takes $x+6$ hours. Adding rates: $\dfrac1x+\dfrac1{x+6}=\dfrac14$. Excluded values: $x\neq0$ and $x\neq-6$.  
> (b) Multiply both sides by the LCD $4x(x+6)$: $4(x+6)+4x=x(x+6)$, so $8x+24=x^2+6x$, so $x^2-2x-24=0$. Factor: $(x-6)(x+4)=0$, so the candidates are $x=6$ and $x=-4$.  
> Check $x=6$: $\frac16+\frac1{12}=\frac2{12}+\frac1{12}=\frac3{12}=\frac14$. ✓  
> Check $x=-4$: $\frac1{-4}+\frac1{2}=-\frac14+\frac24=\frac14$. ✓  
> (c) Neither candidate is an excluded value, so **neither is extraneous**. Both satisfy the equation. But a time of $-4$ hours is impossible in this story, so it is rejected for a *different* reason: the context, not the algebra. The answer is that pipe A takes $6$ hours and pipe B takes $12$ hours.  
> The lesson is that there are two filters. The excluded-value check removes candidates that break the original equation. The meaning check removes candidates that break the real-world situation. A solution must pass both.
