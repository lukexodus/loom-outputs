---
deck: Learning::probability_statistics_01_probability_random_variables_distributions
tags: [weave, ch06]
status: draft
---

Q: [Ch6 / Random Variables] You play a game twice and record $X=3$, then $X=5$. Did the random variable change?
A: No. The rule $X$ stayed fixed; the outcomes, and so the observed values, differed.
Extra: $X$ is the rule that assigns numbers, while $x$ is one particular number it can produce.

---

Q: [Ch6 / Random Variables] Two coins are tossed and $X$ counts heads. Which outcomes make up $\{X=1\}$?
A: $\{HT, TH\}$
Extra: $\{X=x\}$ is an event, so its probability is the total weight of the outcomes sent to $x$.

---

Q: [Ch6 / Random Variables] Why can the values of $X$ have unequal probabilities even when all outcomes are equally likely?
A: Different values can collect different numbers of outcomes.
Extra: For the sum of two fair, independent dice, 7 collects six outcomes but 2 collects only one.

---

Q: [Ch6 / Random Variables] $X$ counts heads in two tosses. If a fair coin is replaced by a biased one, does the rule $X$ change?
A: No. The model's probabilities change, but the rule still counts heads.
Extra: The support can change too: a coin that always lands heads leaves only the value 2.

---

Q: [Ch6 / PMF and CDF] How do you read $P(X=x)$ from the CDF of a discrete variable?
A: Take the height of the jump at $x$.
Extra: $F(x)$ includes everything up to $x$, so the jump is exactly the lump added at $x$.

---

Q: [Ch6 / PMF and CDF] For a fair die, express $P(2\le X\le 5)$ using $F$ and evaluate it.
A: $F(5)-F(1)=2/3$
Extra: To keep the endpoint 2, subtract only the probability below it.

---

Q: [Ch6 / PMF and CDF] When do $P(X<a)$ and $P(X\le a)$ differ?
A: Exactly when $P(X=a)>0$.
Extra: The difference between them is the lump at the endpoint.

---

Q: [Ch6 / PMF and CDF] A simulation of a model-fair die shows a share of 0.181 sixes. What is $p(6)$ under the model?
A: $1/6$
Extra: The stated model defines the PMF; a simulated tally only estimates it.

---

Q: [Ch6 / Expectation] Why does the average of many repeated plays settle near $\sum_x x\,p(x)$?
A: The average equals each value times its observed share, and those shares settle near $p(x)$.
Extra: This relies on repeating the play under the same conditions, without a shared influence that keeps the shares from settling.

---

Q: [Ch6 / Expectation] A fair die has $E[X]=3.5$. Why is this not a forecast of the next roll?
A: It is a long-run average, and 3.5 cannot occur on any single roll.
Extra: An expectation need not be the most likely value or even a possible one.

---

Q: [Ch6 / Expectation] A ticket pays 100 with probability 0.01 and 0 otherwise. What is the expected payout?
A: 1
Extra: A rare, distant value pulls the balance point away from the most likely value, 0.

---

Q: [Ch6 / Expectation] $X$ is 0 with probability 0.75 and 8 with probability 0.25. Why does the distribution balance at 2?
A: The weighted pulls match: $2(0.75)=6(0.25)=1.5$.
Extra: A pull is distance from the balance point times probability.

---

Q: [Ch6 / Transformed Values] $X$ is 0 or 10 with equal probability, and the cost is $X^2$. What is the expected cost?
A: $0(0.5)+100(0.5)=50$
Extra: This is not $(E[X])^2=25$, because the curved rule must be applied before averaging.

---

Q: [Ch6 / Transformed Values] $X$ is 0 or 10 with equal probability, and the payout is $\min(X,6)$. What is the expected payout?
A: $0(0.5)+6(0.5)=3$
Extra: Plugging in the mean gives $\min(5,6)=5$, which misses the effect of the cap.

---

Q: [Ch6 / Transformed Values] Which form of rule $g$ guarantees $E[g(X)]=g(E[X])$ for every distribution of $X$ with a finite list of values?
A: $g(x)=ax+b$
Extra: A curved rule may match in one special case, but one match proves nothing in general.

---

Q: [Ch6 / Transformed Values] When computing $E[g(X)]$ from a PMF table, why are the probabilities not transformed?
A: $g$ changes the number attached to each outcome, not the chance of that outcome.
Extra: If two values of $x$ give the same $g(x)$, their probabilities add in the PMF of $g(X)$.

---

Q: [Ch6 / Linearity] Why is $E[I_A]=P(A)$ for an indicator $I_A$?
A: $E[I_A]=1\cdot P(A)+0\cdot(1-P(A))=P(A)$.
Extra: This turns an expected count into a sum of probabilities.

---

Q: [Ch6 / Linearity] Why does $E[X+Y]=E[X]+E[Y]$ hold even when $X$ and $Y$ are dependent?
A: Expectation is a weighted sum over outcomes, so its additions can be regrouped.
Extra: The regrouping never uses any relationship between $X$ and $Y$.

---

Q: [Ch6 / Indicator Counting] $n$ hats are returned to their $n$ owners in a uniformly random order. What is the expected number of correct returns?
A: $n\cdot\frac{1}{n}=1$
Extra: One indicator per owner works even though the indicators are dependent.

---

Q: [Ch6 / Indicator Counting] Six fair rolls give an expected one six. Why does this not guarantee at least one six?
A: An expected count is an average, not the chance of the event occurring.
Extra: With independent rolls, $P(\text{at least one six})=1-(5/6)^6\approx 0.665$.

---

Q: [Ch6 / Linearity Boundary] Let $X=Y$, taking 0 or 1 with equal probability. Does $E[XY]=E[X]E[Y]$?
A: No: $E[XY]=0.5$, while $E[X]E[Y]=0.25$.
Extra: Linearity covers sums, not products; independence would justify the product rule here.

---

Q: [Ch6 / Variance] Why can't the average signed deviation $E[X-\mu]$ measure spread?
A: It is always 0 because positive and negative deviations cancel.
Extra: Squaring stops the cancellation, but it discards direction and gives far values more influence.

---

Q: [Ch6 / Variance] $X$ is a time in minutes. Why report its SD rather than its variance when describing spread?
A: SD is in minutes, while variance is in squared minutes.
Extra: Taking the square root restores the original scale.

---

Q: [Ch6 / Variance] If $E[X]=3$ and $E[X^2]=13$, what is $\text{SD}(X)$?
A: $\sqrt{13-3^2}=2$
Extra: $E[X^2]-(E[X])^2$ gives the variance, so the square root is still needed.

---

Q: [Ch6 / Variance Boundary] $Y$ is $-2, 0, 2$ with probabilities $1/8, 3/4, 1/8$. Its SD is 1; is that its average distance from the mean?
A: No. The average distance is 0.5.
Extra: SD takes the root after averaging squared distances, so far values weigh more.

---

Q: [Ch6 / Variance Boundary] $X=\pm1$ equally; $Y=-2,0,2$ with probabilities $1/8,3/4,1/8$. Both have mean 0 and variance 1. Which can reach 2?
A: Only $Y$, with $P(Y\ge 2)=1/8$.
Extra: Matching mean and variance does not mean matching shape or threshold risk.

---

Q: [Ch6 / Joint Tables] Why can't the two margins alone determine a joint table?
A: Different ways of pairing the values can produce the same row and column totals.
Extra: Two fair 0/1 variables have the same margins whether they are independent or always equal.

---

Q: [Ch6 / Joint Tables] $P(X=1)=0.6$, $P(Y=1)=0.5$, and $P(X=1,Y=1)=0.4$. Are $X$ and $Y$ independent?
A: No. Independence would require that cell to be $0.6\times0.5=0.3$.
Extra: One failing cell disproves independence, but proving it requires the rule in every cell.

---

Q: [Ch6 / Scaling] If $\text{Var}(X)=4$, what is $\text{Var}(-3X+5)$?
A: $(-3)^2\cdot4=36$
Extra: Adding 5 leaves distances unchanged, while multiplying by $-3$ triples them.

---

Q: [Ch6 / Sums] If $\text{Var}(X)=4$ and $Y=X$, what is $\text{Var}(X+Y)$?
A: $\text{Var}(2X)=16$
Extra: Adding the separate variances gives 8 and misses the effect of moving together.

---

Q: [Ch6 / Differences] $X$ and $Y$ are independent with variances 4 and 9. What is $\text{Var}(X-Y)$?
A: 13
Extra: The minus sign is squared for $Y$'s variance, and independence removes the cross term.

---

Q: [Ch6 / Sums Boundary] If $\text{Var}(X+Y)=\text{Var}(X)+\text{Var}(Y)$, must $X$ and $Y$ be independent?
A: No. The cross term can be zero for dependent variables.
Extra: Example: $X$ is uniform on $\{-1,0,1\}$ and $Y=X^2$.

---

Q: [Ch6 / Law of Large Numbers] For independent, identically distributed trials with finite variance, why does the SD of the sample mean fall as $\sigma/\sqrt n$?
A: The sum has variance $n\sigma^2$, and dividing by $n$ makes it $\sigma^2/n$.
Extra: Independence lets the variances add, and the square root converts variance to SD.

---

Q: [Ch6 / Law of Large Numbers] The SD of a mean of 25 independent, identically distributed trials is 2. How many trials make it 0.2?
A: 2500
Extra: A tenfold reduction in wobble needs 100 times as many trials.

---

Q: [Ch6 / Share vs Count] With more fair, independent tosses, the head share closes in on 0.5. Does the head count typically close in on $n/2$?
A: No. Its typical gap grows like $\sqrt n$.
Extra: Dividing that gap by $n$ still makes the gap in the share shrink.

---

Q: [Ch6 / Gambler's Fallacy] A fair coin with independent tosses has just shown 10 heads. What is the chance of tails next?
A: $1/2$
Extra: An early imbalance is diluted by later tosses, not repaid.

---

Q: [Ch6 / LLN Meaning] Does the law of large numbers guarantee that one very large batch has a mean within a chosen margin of $\mu$?
A: No. It says the chance of missing by at least that margin approaches 0.
Extra: A small probability of a miss is different from impossibility.

---

Q: [Ch6 / LLN Boundary] A scale adds the same 2 g error to every reading. Why won't averaging more readings remove it?
A: The error is shared, so it survives in the average unchanged.
Extra: More trials can reduce independent noise, but not a common offset.
