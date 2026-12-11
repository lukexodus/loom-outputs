## Chapter 4 Synthesis: Inequalities and Absolute Value

This chapter has one big idea: **an inequality describes a region of the number line, and every move you make must keep that region the same.** Order moves tell you which steps are safe. Intervals describe the region. Absolute value gives you a distance-based way to build that region.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  A["a < b means b - a is positive"] --> B["Add or subtract: gap unchanged, order kept"]
  A --> C["Multiply by positive: gap stays positive, order kept"]
  A --> D["Multiply by negative: gap changes sign, order reversed"]
  B --> E["Solve linear inequality, outside in"]
  C --> E
  D --> E
  E --> F["Answer is a region: symbols, picture, interval"]
  F --> G["AND or chain: find the overlap"]
  F --> H["OR: solve each part separately"]
  F --> I["Endpoint check: bracket if included, parenthesis if not"]
  J["Absolute value: distance from a center"] --> K["Distance less than r: both limits at once"]
  J --> L["Distance greater than r: either side works"]
  K --> G
  L --> H
  K --> E
  L --> E
  M["Condition r is positive"] --> K
  M --> L
  M --> N["If r is zero or negative: check for no solutions or all numbers"]
  I --> O["Verify: test inside, at each endpoint, and outside"]
  G --> O
  H --> O
```

**How to read it:** The top three arrows are the "legal moves" from Unit 1. They feed the solving routine in Unit 2. Unit 3 turns a distance statement into a chain or an "or", which then flows back into the same solving routine. Everything ends at the same checkpoint: test your answer.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when… | Use the second when… | Typical failure mode |
| --- | --- | --- | --- |
| **Add/subtract** vs **multiply/divide by a negative** | You are moving a term across. The symbol stays. | You are dividing or multiplying **by** a negative. The symbol reverses. | Flipping the symbol just because a negative number appears, as in $x - 5 < 2$. |
| **Chain** ($a<x<b$) vs **"or"** ($x<a$ or $x>b$) | Both conditions must hold ("and"). The answer is one connected piece. | Either condition is enough. The answer is two separate pieces. | Writing an "or" answer as $2 > x > 5$, which describes no numbers at all. |
| **Bracket / filled circle** vs **parenthesis / open circle** | The symbol is $\le$ or $\ge$, so the endpoint is included. | The symbol is $<$ or $>$, so the endpoint is excluded. Always use one next to $\infty$. | Putting a bracket next to $\infty$, or including an endpoint a strict inequality excludes. |
| $\lvert x-a\rvert < r$ vs $\lvert x-a\rvert > r$ | "Closer than $r$ to $a$": $a-r<x<a+r$ (a chain). | "Farther than $r$ from $a$": $x<a-r$ or $x>a+r$. | Mixing up which one gives a chain and which gives "or". Test one number to catch this. |
| **Solving an equation** vs **solving an inequality** | One or a few answers are expected. | A whole region is expected. Check inside, endpoint, and outside. | Giving a single number as "the answer" to an inequality. |
| $\lvert a+b\rvert$ vs $\lvert a\rvert+\lvert b\rvert$ | They match only when $a$ and $b$ have the same sign, or one is zero. | If the signs differ, $\lvert a+b\rvert$ is smaller. | Treating the bars as if they "distribute" over addition. |
| **Normal case** ($r>0$) vs **boundary case** ($r\le 0$) | Use the chain/"or" rules. | $\lvert u\rvert<r$ with $r\le 0$ has no solutions. $\lvert u\rvert>r$ with $r<0$ is true for every number. | Blindly applying $-r<u<r$ when $r$ is negative. |

### Interleaved Practice Set

Try these without looking at which unit they come from. Decide first what each one is asking.

> [!question]  
> **Problem 1.** Solve $-3x + 4 \le 13$. Write your answer as an inequality, describe the picture, and write it in interval notation. Then test three numbers.

> [!check]- Answer & Why  
> Subtract 4: $-3x \le 9$.  
> Divide by $-3$. This is a negative divisor, so **reverse the symbol**: $x \ge -3$.
>
> - Picture: filled circle at $-3$, shaded to the right.
> - Interval: $[-3, \infty)$. The bracket is there because of $\ge$. The parenthesis is there because of $\infty$.
>
> Checks:
>
> - $x=0$ (inside): $-0+4=4\le 13$ ✓
> - $x=-3$ (endpoint): $9+4=13\le 13$ ✓
> - $x=-4$ (outside): $12+4=16\le 13$ is false ✓ (correctly excluded)
>
> The negative sign on $-3x$ was *in sight*, but only the division **by** $-3$ caused the flip.

> [!question]  
> **Problem 2.** Solve $\lvert x-2\rvert > 3$. Say in words what it means, then write the answer in interval notation.

> [!check]- Answer & Why  
> In words: "$x$ is **more than 3 away** from 2." Farther than $r$ means **either side works**, so this is an "or":  
> $x-2<-3$ or $x-2>3$, which gives $x<-1$ or $x>5$.
>
> Interval: $(-\infty,-1)\cup(5,\infty)$. Both ends are open because the inequality is strict.
>
> Checks:
>
> - $x=0$: distance is 2, which is not more than 3, so it is correctly excluded.
> - $x=-1$: distance is exactly 3, not more than 3, so it is excluded.
> - $x=6$: distance is 4 ✓
>
> Writing this as $-1 > x > 5$ would be wrong, because no number is both less than $-1$ and greater than 5.

> [!question]  
> **Problem 3.** Solve $\lvert 3-x\rvert < 4$. (Careful: the $x$ has a negative in front of it.)

> [!check]- Answer & Why  
> "Distance less than 4" means a chain:  
> $-4 < 3-x < 4$.
>
> Subtract 3 from every part: $-7 < -x < 1$.  
> Multiply every part by $-1$. This is a negative multiplier, so **reverse both symbols**: $7 > x > -1$, which reads best as $-1 < x < 7$.
>
> Interval: $(-1, 7)$.
>
> Cross-check: $\lvert 3-x\rvert=\lvert x-3\rvert$ is the distance from 3. Numbers within 4 of 3 run from $-1$ to $7$ ✓. Test $x=3$: $\lvert 0\rvert=0<4$ ✓. Test $x=7$: $\lvert -4\rvert=4$, which is not less than 4, so it is correctly excluded.

> [!question]  
> **Problem 4.** A taxi charges $4 plus $2 per kilometer. You have at most $20. Let $x$ be the number of kilometers. Write and solve an inequality, then give the full set of sensible answers.

> [!check]- Answer & Why  
> Cost: $4 + 2x \le 20$.  
> Subtract 4: $2x \le 16$.  
> Divide by 2 (a positive, so **no flip**): $x \le 8$.
>
> But distance can't be negative, so there is a hidden "and" condition: $x \ge 0$.  
> Combine as a chain: $0 \le x \le 8$. Interval: $[0, 8]$.
>
> Checks: $x=8$ costs exactly $20 ✓ (included, because of $\le$). $x=9$ costs $22, over budget, so it is excluded. The algebra alone gave $(-\infty, 8]$, but real-world restrictions can shrink the region.

### Novel Transfer Challenge

> [!question]  
> A drone flies along a straight road, and its position $x$ is measured in meters from the start of the road. Two rules apply:
>
> - **Rule 1:** The drone must stay within 50 m of the control tower at $x=120$.
> - **Rule 2:** The drone must stay at least 20 m away from a tall wall at $x=140$.
>
> Find all positions $x$ where the drone may fly. Write your answer in interval notation, and then test one number inside, one at each kind of endpoint, and one outside.

> [!check]- Answer & Why  
> **Translate each rule into distance language.**
>
> - Rule 1: $\lvert x-120\rvert \le 50$. "Within" means a chain: $-50 \le x-120 \le 50$, so $70 \le x \le 170$.
> - Rule 2: $\lvert x-140\rvert \ge 20$. "At least 20 away" means either side works, so it is an "or": $x-140 \le -20$ or $x-140 \ge 20$, which gives $x \le 120$ or $x \ge 160$.
>
> **Combine with "and" (find the overlap).** The drone must satisfy both rules.
>
> - Within $[70,170]$, the part where $x\le 120$ is $[70,120]$.
> - Within $[70,170]$, the part where $x\ge 160$ is $[160,170]$.
>
> **Answer:** $[70,120]\cup[160,170]$. All four endpoints are included because both rules use $\le$ or $\ge$.
>
> **Checks:**
>
> - Inside: $x=100$ is 20 from the tower and 40 from the wall ✓
> - Endpoint: $x=120$ is 0 from the tower and exactly 20 from the wall ✓ (allowed). $x=160$ is 40 from the tower and exactly 20 from the wall ✓ (allowed).
> - Outside: $x=140$ is right at the wall, 0 away, which breaks Rule 2 ✓ (excluded). $x=171$ is 51 from the tower, which breaks Rule 1 ✓ (excluded).
>
> This problem uses every unit: the chain and the "or" come from absolute value as distance, the overlap comes from linear inequalities and intervals, and the brackets come from the endpoint rule. Each rewrite keeps the same solution set, so the final answer is trustworthy.
