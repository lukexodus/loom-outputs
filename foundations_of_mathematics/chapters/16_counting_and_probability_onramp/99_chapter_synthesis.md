## Chapter 16 Synthesis: Counting and Probability On-Ramp

The six units form one pipeline. **Sets** say *which* outcomes count. **Counting** says *how many* outcomes there are. **Probability** turns those counts into weights. **Conditioning** changes the reference group. **Random variables** turn outcomes into numbers that can be averaged. Most errors in this chapter come from using the right tool on the wrong question, so this sheet focuses on choosing the tool.

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    S["Sample space S<br/>all outcomes"] --> EV["Event = subset of S<br/>(statement → outcomes)"]
    EV --> OPS["Set operations<br/>or → ∪, and → ∩, not → complement"]

    S --> CNT{"How many outcomes?<br/>Does order matter?"}
    CNT -->|"roles / positions / stages"| MULT["Multiplication principle<br/>n!, P(n,k), n^k"]
    MULT -->|"each group appears k! times<br/>→ divide by k!"| COMB["Combinations C(n,k)<br/>unordered subsets"]
    COMB -->|"which brackets supply b"| BIN["Binomial theorem<br/>coefficients = C(n,k)"]

    MULT --> EQ["Equally likely model<br/>P(A) = n(A) / n(S)"]
    COMB --> EQ
    OPS --> RULES["Complement: 1 − P(A)<br/>Addition: subtract overlap once"]
    EQ --> RULES

    RULES --> COND["Conditional P(A|B)<br/>shrink S to B, divide by P(B)"]
    COND --> TREE["Multiplication rule<br/>path = multiply, paths = add"]
    COND --> IND["Independence test<br/>P(A∩B) = P(A)P(B)?"]
    COND --> BAYES["Bayes: flip the direction<br/>P(A|B) from P(B|A)"]

    S --> RV["Random variable X<br/>function: outcome → number"]
    EQ --> DIST["Distribution P(X = x)<br/>non-negative, sums to 1"]
    RV --> DIST
    BIN -.->|"C(n,k)/2^n gives<br/>coin-flip distributions"| DIST
    DIST --> EX["Expected value E(X) = Σ x·p<br/>long-run average"]
```

**How to read it:** every probability question starts at $S$. Before you compute anything, you need to know what the outcomes are and whether they really are equally likely.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when… | Use the second when… | Failure mode if swapped |
| --- | --- | --- | --- |
| **Permutation $P(n,k)$** vs **Combination $\binom{n}{k}$** | Chosen items get roles, ranks, or positions ("president, VP, secretary") | Chosen items form a group with no roles ("a 3-person committee") | A permutation used for a committee overcounts by a factor of $k!$. A combination used for officers undercounts by the same factor. |
| **Repeats allowed $n^k$** vs **No repeats $P(n,k)$** | Items can be reused (PIN digits, drawing *with* replacement) | Each item is used at most once (seating people, drawing *without* replacement) | Using $n^k$ for people in seats counts arrangements where one person sits in two seats. |
| **"A or B" $(A\cup B)$** vs **"Exactly one"** | At least one is true, and the overlap is included | One is true and the other is not, so the overlap is removed | Removing the overlap from a plain "or" gives a count that is too small. |
| **$P(A\cap B)$** vs **$P(A\mid B)$** | The share of *all* of $S$ where both are true | The share *of $B$* where $A$ is also true | Dividing by $n(S)$ instead of $n(B)$ makes conditional answers too small. |
| **$P(A\mid B)$** vs **$P(B\mid A)$** | The reference group is $B$ | The reference group is $A$ | The two directions have the same overlap but different denominators. Treating them as equal is the false-alarm trap. |
| **Mutually exclusive** vs **Independent** | Events *cannot* both happen: $P(A\cap B)=0$ | Knowing one *doesn't change* the other's probability: $P(A\cap B)=P(A)P(B)$ | If both events have positive probability, exclusive events are always *dependent*. Learning one rules out the other. |
| **Complement $1-P(\text{none})$** vs **Direct count** | "At least one…" with many cases to add | One or two simple cases to add | Direct counting of "at least one" often double-counts or misses cases. |
| **$\frac{n(A)}{n(S)}$** vs **Weighted model** | Symmetry justifies equal weights (fair die, random draw) | Outcomes have different weights (sum of two dice, number of heads) | Listing $\{0,1,2,3,4\}$ heads and giving each $\tfrac15$ is wrong. Those outcomes are not equally likely. |
| **$E(X)$** vs **Most likely value** | You want the long-run average over many trials | You want the single most probable outcome | Expecting $E(X)$ on one trial. $E(X)$ may not even be a possible outcome. |

### Interleaved Practice Set

> [!question] Problem 1: The club election  
> A club has 8 members: 3 seniors and 5 juniors.  
> **(a)** In how many ways can the club fill the posts of president, vice-president, and secretary?  
> **(b)** In how many ways can it choose a 3-person planning committee?  
> **(c)** A committee is chosen at random. What is the probability that it includes **at least one** senior?

> [!check]- Answer & Why  
> **(a) $336$.** The posts are distinct roles, so order matters:
>
> $$
> P(8,3) = 8\cdot 7\cdot 6 = 336.
> $$
>
> **(b) $56$.** A committee has no roles. Each group of 3 appears in $3! = 6$ of the ordered lists, so divide:
>
> $$
> \binom{8}{3} = \frac{336}{6} = 56.
> $$
>
> **(c) $\tfrac{23}{28} \approx 0.82$.** "At least one" points to the complement, "no seniors", which means all 3 members come from the 5 juniors:
>
> $$
> P(\text{no seniors}) = \frac{\binom{5}{3}}{\binom{8}{3}} = \frac{10}{56}, \qquad P(\text{at least one}) = 1 - \frac{10}{56} = \frac{46}{56} = \frac{23}{28}.
> $$
>
> **Why the units connect:** the same 8 people produce 336 or 56 depending only on whether roles exist. Part (c) uses combinations in *both* the numerator and the denominator. Every random committee is equally likely, so the ratio of counts is valid.

> [!question] Problem 2: Two dice, two directions  
> Roll two fair dice. Let $A$ = "the sum is 8" and $B$ = "at least one die shows a 3."  
> **(a)** Find $P(A\cup B)$.  
> **(b)** Find $P(A\mid B)$ and $P(B\mid A)$. Are they equal?  
> **(c)** Are $A$ and $B$ independent?

> [!check]- Answer & Why  
> **Fix $S$ first:** there are 36 equally likely ordered pairs (die 1, die 2).
>
> - $A = \{(2,6),(3,5),(4,4),(5,3),(6,2)\}$, so $n(A)=5$.
> - $B$: use the complement. "No 3 on either die" gives $5\cdot5 = 25$ pairs, so $n(B) = 36 - 25 = 11$.
> - $A\cap B = \{(3,5),(5,3)\}$, so $n(A\cap B) = 2$.
>
> **(a) $\tfrac{7}{18}$.** The overlap was counted in both $A$ and $B$, so subtract it once:
>
> $$
> P(A\cup B) = \frac{5 + 11 - 2}{36} = \frac{14}{36} = \frac{7}{18}.
> $$
>
> **(b) $P(A\mid B) = \tfrac{2}{11}$ and $P(B\mid A) = \tfrac{2}{5}$.** They are not equal. The overlap is 2 in both cases, but the reference groups differ: 11 outcomes in $B$, 5 outcomes in $A$.
>
> **(c) Not independent.** $P(A)\,P(B) = \tfrac{5}{36}\cdot\tfrac{11}{36} = \tfrac{55}{1296}$, while $P(A\cap B) = \tfrac{2}{36} = \tfrac{72}{1296}$. Equivalently, $P(A\mid B) = \tfrac{2}{11} \approx 0.18$ is greater than $P(A) = \tfrac{5}{36} \approx 0.14$, so learning $B$ changes the chance of $A$.
>
> **Why:** this one problem uses set operations, multiplication counting ($5\cdot 5$), the complement, the addition rule, and conditional probability in both directions.

> [!question] Problem 3: Four coin flips and a side bet  
> Flip a fair coin 4 times. Let $X$ = the number of heads.  
> **(a)** A classmate says: "$X$ can be 0, 1, 2, 3, or 4, so each value has probability $\tfrac15$." Correct this and give the true distribution of $X$.  
> **(b)** Find $E(X)$.  
> **(c)** A game pays **$10** for 4 heads and **$2** for exactly 3 heads, and you **lose $1** otherwise. What is your expected winnings per game?

> [!check]- Answer & Why  
> **(a)** The 5 values are *not* equally likely. The equally likely outcomes are the $2^4 = 16$ sequences, such as HHTH. The number of sequences with exactly $k$ heads is the number of ways to choose which $k$ of the 4 flips are heads, $\binom{4}{k}$:
>
| $x$ | 0 | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- | --- |
| $P(X=x)$ | $\tfrac{1}{16}$ | $\tfrac{4}{16}$ | $\tfrac{6}{16}$ | $\tfrac{4}{16}$ | $\tfrac{1}{16}$ |
>
> These are the binomial coefficients of $(a+b)^4$. For example, the coefficient of $a^2b^2$ is $\binom42=6$, the same count as the sequences with exactly 2 heads. Check: $1+4+6+4+1 = 16$, so the probabilities sum to 1.
>
> **(b) $E(X) = 2$.**
>
> $$
> E(X) = \frac{0\cdot1 + 1\cdot4 + 2\cdot6 + 3\cdot4 + 4\cdot1}{16} = \frac{32}{16} = 2.
> $$
>
> **(c) About $0.44 per game.** $P(\text{4 heads}) = \tfrac{1}{16}$, $P(\text{exactly 3}) = \tfrac{4}{16}$, and $P(\text{otherwise}) = 1 - \tfrac{5}{16} = \tfrac{11}{16}$.
>
> $$
> E(W) = 10\cdot\tfrac{1}{16} + 2\cdot\tfrac{4}{16} + (-1)\cdot\tfrac{11}{16} = \frac{10 + 8 - 11}{16} = \frac{7}{16} \approx \$0.44.
> $$
>
> You lose money on most single games (11 of every 16), yet you come out ahead over many games. Rare large payoffs pull $E(W)$ upward.

> [!question] Problem 4: Drawing marbles without replacement  
> A bag holds 4 red and 6 blue marbles. Draw two marbles, one after the other, **without replacement**.  
> **(a)** Find $P(\text{both red})$ in two ways: with a tree (multiplying along a path) and with combinations.  
> **(b)** Find $P(\text{2nd red} \mid \text{1st red})$ and compare it with $P(\text{2nd red})$. Are the draws independent?  
> **(c)** Let $R$ = the number of red marbles drawn. Find $E(R)$.

> [!check]- Answer & Why  
> **(a) $\tfrac{2}{15}$ both ways.**
>
> - Tree: $\tfrac{4}{10}\cdot\tfrac{3}{9} = \tfrac{12}{90} = \tfrac{2}{15}$.
> - Combinations: $\dfrac{\binom42}{\binom{10}{2}} = \dfrac{6}{45} = \dfrac{2}{15}$.
>
> The ordered method and the unordered method agree, as long as you count the same way in the numerator and the denominator.
>
> **(b)** $P(\text{2nd red}\mid\text{1st red}) = \tfrac{3}{9} = \tfrac13$, because one red marble is already gone. Unconditionally, add the two paths that end in red:
>
> $$
> P(\text{2nd red}) = \tfrac{4}{10}\cdot\tfrac{3}{9} + \tfrac{6}{10}\cdot\tfrac{4}{9} = \tfrac{12+24}{90} = \tfrac{36}{90} = \tfrac{2}{5}.
> $$
>
> Since $\tfrac13 \ne \tfrac25$, the draws are **dependent**. Drawing without replacement changes what is left in the bag.
>
> **(c) $E(R) = 0.8$.**
>
> - $P(R=0) = \tfrac{\binom62}{45} = \tfrac{15}{45}$
> - $P(R=1) = \tfrac{4\cdot6}{45} = \tfrac{24}{45}$
> - $P(R=2) = \tfrac{6}{45}$
>
> Check: $15+24+6 = 45$.
>
> $$
> E(R) = \frac{0\cdot15 + 1\cdot24 + 2\cdot6}{45} = \frac{36}{45} = 0.8.
> $$
>
> $R$ can never actually equal 0.8. That is expected, because $E(R)$ is a long-run average, not a possible outcome.

### Novel Transfer Challenge

> [!question] The digital card pack  
> A mobile game sells a **card pack** for **4.5 coins**. Each pack contains 3 cards drawn at random, with no duplicates, from a set of 6 distinct cards: **4 common** cards (resale value 1 coin each) and **2 rare** cards (resale value 3 coins each). The order in which cards are revealed doesn't affect their value.  
> **(a)** How many different packs (sets of cards) are possible? If the game also animates the *reveal order*, how many different reveal sequences are there?  
> **(b)** Let $V$ = the total resale value of a pack. Find the probability distribution of $V$.  
> **(c)** Find $E(V)$. Is buying packs and reselling the cards profitable in the long run? On a *single* pack, what is the chance of losing coins?  
> **(d)** A player opens a pack and the screen shows "Rare card found!" Given this, what is the probability that the pack contains **both** rares?  
> **(e)** Someone argues: "$V$ can only be 3, 5, or 7, so the average is $\frac{3+5+7}{3}=5$, and that matches $E(V)$, so the values must be equally likely." What is wrong with this argument?

> [!check]- Answer & Why  
> **(a) 20 packs and 120 reveal sequences.** A pack is a set of cards, so $\binom{6}{3} = 20$. Reveal sequences give each card a position, so $P(6,3) = 6\cdot5\cdot4 = 120$. Check: $120 = 20\cdot 3!$, because each pack can be revealed in $3! = 6$ orders.
>
> **(b)** Let $H$ = the number of rares in the pack. Then $V = 3H + 1\cdot(3-H) = 3 + 2H$.
>
| Rares $H$ | Count of packs | $V$ | $P(V)$ |
| --- | --- | --- | --- |
| 0 | $\binom43 = 4$ | 3 | $\tfrac{4}{20} = \tfrac15$ |
| 1 | $\binom21\binom42 = 2\cdot6 = 12$ | 5 | $\tfrac{12}{20} = \tfrac35$ |
| 2 | $\binom22\binom41 = 4$ | 7 | $\tfrac{4}{20} = \tfrac15$ |
>
> Check: $4+12+4 = 20$, so the probabilities sum to 1.
>
> **(c) $E(V) = 5$ coins.**
>
> $$
> E(V) = 3\cdot\tfrac15 + 5\cdot\tfrac35 + 7\cdot\tfrac15 = \frac{3+15+7}{5} = 5.
> $$
>
> Since $5 > 4.5$, you gain about **0.5 coins per pack** in the long run. On a single pack, you lose coins only when $V = 3$, which has probability $\tfrac15 = 20\%$. A positive expected value doesn't guarantee a profit on any one trial.
>
> **(d) $\tfrac14$.** You have learned the event $B$ = "at least one rare," so shrink the sample space to $B$:
>
> - $n(B) = 20 - 4 = 16$ (complement of "no rares")
> - $n(\text{both rares} \cap B) = 4$, because every both-rares pack is already inside $B$
>
> $$
> P(\text{both}\mid B) = \frac{4}{16} = \frac14.
> $$
>
> Compare this with the unconditional $P(\text{both}) = \tfrac{4}{20} = \tfrac15$. The news raises the probability because the reference group shrank.
>
> **(e)** The argument reaches the right number for the wrong reason. The true probabilities are $\tfrac15, \tfrac35, \tfrac15$, not $\tfrac13$ each. The equal-weight average happens to match $E(V)$ only because this distribution is **symmetric** around 5. Change the prices and the argument breaks. For example, if rares were worth 10 coins, the values would be 3, 12, and 21. Then $E(V) = \tfrac{3 + 36 + 21}{5} = 12$, which still matches the equal-weight average because of the same symmetry. But change the *mix* to 3 rares and 3 commons, and the counts become 1, 9, 9, 1 out of 20, so the weights shift. The rule from the anchors stands: an equal-weight average equals $E(X)$ **only** when the values are equally likely or the weights happen to balance. Always compute the weights.
>
> **Units used:** sets (complement, conditioning event), ordered vs. unordered counting, combinations as a product of independent choices ($\binom21\binom42$), equally likely probability, conditional probability, a random variable as a function ($V = 3+2H$), and expected value versus a single trial.
