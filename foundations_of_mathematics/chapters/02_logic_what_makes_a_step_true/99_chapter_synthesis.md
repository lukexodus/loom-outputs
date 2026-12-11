## Chapter 2 Synthesis: Logic: What Makes a Step True

This chapter builds one idea in four layers. A claim must be true or false, and that depends on *which numbers* it covers (Unit 1). Claims connect through "if-then" arrows, and each arrow has a direction (Unit 2). The equals sign is itself a claim, so equations have solution sets (Unit 3). A proof is a chain of claims, each with a stated reason (Unit 4).

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
  S["Statement: true or false, not both"]
  O["Open sentence: unfixed letter, no truth value yet"]
  G["Group of allowed numbers"]
  FA["For all: every number in the group"]
  EX["There exists: at least one number in the group"]
  CE["Counterexample: one failure makes a for-all claim false"]
  WIT["One success makes a there-exists claim true"]
  IMP["Implication P implies Q: false only when P true and Q false"]
  CON["Converse: swap. Needs a separate check"]
  CPOS["Contrapositive: swap and negate. Always agrees with original"]
  IFF["Equivalence: both directions hold"]
  EQ["Equals sign: a statement, not a command"]
  SOL["Solution: a number that makes the equation true"]
  SSET["Solution set: all solutions, possibly empty"]
  EQV["Equivalent equations: same solution set"]
  DEF["Definitions: even is 2k, odd is 2k+1"]
  ARB["Arbitrary element: a letter for any object meeting the hypothesis"]
  PROOF["Direct proof: hypothesis, unpack, justified steps, repack, conclusion"]

  O -->|"fix the letter or add a quantifier"| S
  G -->|"decides the verdict"| FA
  G -->|"decides the verdict"| EX
  FA -->|"one failing number"| CE
  EX -->|"one working number"| WIT
  S --> IMP
  IMP -->|"swap sides"| CON
  IMP -->|"swap and negate"| CPOS
  IMP -->|"plus the converse"| IFF
  CE -->|"lands in the broken row"| IMP
  EQ -->|"is a statement, so substitute to test"| SOL
  SOL -->|"collect all of them"| SSET
  G -->|"state the allowed numbers first"| SSET
  IFF -->|"same truth in same situations"| EQV
  SSET -->|"same set"| EQV
  FA -->|"a proof must cover every number"| ARB
  DEF --> PROOF
  ARB --> PROOF
  EQ -->|"each step is a checkable equality"| PROOF
  IMP -->|"proof shows hypothesis leads to conclusion"| PROOF
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when... | Use B when... | Failure mode |
| --- | --- | --- | --- |
| **Examples vs. proof** | A: you want to *refute* a "for all" claim. One counterexample is enough. | B: you want to *establish* a "for all" claim. You need a reason that covers every number. | Thinking "many examples prove it." Examples cover only the numbers tried. |
| **For all ($\forall$) vs. there exists ($\exists$)** | A: the claim must hold for every number in the group. One failure makes it false. | B: the claim needs at least one number. One success makes it true. | Hunting for one failure to disprove a "there exists" claim, or one success to prove a "for all" claim. |
| **Open sentence vs. statement** | A: it has an unfixed letter (like $x+3=7$), so it has no truth value yet. | B: every letter is fixed or quantified, so it is true or false. | Calling "$x+3=7$" true or false without saying which $x$, or "for all $x$" or "for some $x$". |
| **Always / sometimes / never** | A: one true case and one false case means *sometimes*. | B: a reason covering every number means *always* or *never*. | Answering "always" after checking a few true cases. |
| **Converse vs. contrapositive** | A: contrapositive (swap and negate) always agrees with the original. | B: converse (swap only) is a separate fact and may disagree. | Treating the converse as "the same thing." Example: $x=3 \Rightarrow x^2=9$ is true, but $x^2=9 \Rightarrow x=3$ fails at $x=-3$. |
| **"If" vs. "only if" vs. "iff"** | A: "$P$ if $Q$" gives $Q \Rightarrow P$. "$P$ only if $Q$" gives $P \Rightarrow Q$. | B: "$P \Leftrightarrow Q$" needs both directions checked. | Proving one direction and claiming equivalence. |
| **Equals sign as statement vs. as "answer comes next"** | A: "$a=b$" says the two sides have the same value, and a chain says every entry has that value. | B: "$=$ then the result" is a habit of reading it as a command. | $3+4=7+2=9$ claims $3+4=9$, which is false. Also $x=x+1$ has solution set $\varnothing$. |
| **Solution vs. solution set** | A: a solution is one number that makes the equation true after substitution. | B: the solution set is *all* of them, and it can be one number, many, all numbers, or empty. | Stopping after finding one solution. Forgetting to state the allowed numbers. |
| **Equivalent vs. merely implied equations** | A: equivalent means the same solution set (arrows both ways). | B: a one-way implication gives only a subset relation. | Treating "$x=4 \Rightarrow x^2=16$" as if it were equivalence. The counterexample $x=-4$ shows it is not. |
| **Arbitrary element vs. specific example (in a proof)** | A: arbitrary means a letter for *any* object meeting the hypothesis, with fresh letters for each unpacked definition. | B: a specific example (like $a=4$) only covers that one case. | "Proving" a general claim by plugging in numbers, or reusing one letter $k$ for two different integers. |
| **Hypothesis vs. conclusion in a proof** | A: the hypothesis is the first line and may be assumed. | B: the conclusion is the *last* line and must be earned. | Assuming the conclusion at the start (circular reasoning). |

### Interleaved Practice Set

> [!question] Problem 1: One claim, three lenses  
> Work in the integers. Consider the claim: "If $x^2=25$, then $x=5$."  
> (a) Is the claim true? If not, give a counterexample.  
> (b) Write its converse. Is the converse true?  
> (c) Are the equations $x^2=25$ and $x=5$ equivalent over the integers? What if the allowed numbers are only positive integers?

> [!check]- Answer & Why  
> **(a)** False. Take $x=-5$. The if-part is true, since $(-5)^2=25$, but the then-part is false, since $-5\neq 5$. This is the broken row of an implication, so the counterexample refutes the claim.
>
> **(b)** The converse is "If $x=5$, then $x^2=25$." It is true, because substituting $5$ gives $25$. This shows an implication can hold in one direction and fail in the other.
>
> **(c)** Over all integers, the solution sets are $\{5,-5\}$ and $\{5\}$. They differ, so the equations are **not** equivalent. Only one direction holds, which gives a subset relation. Over *positive* integers, both solution sets are $\{5\}$, so they **are** equivalent. Changing the group of numbers changed the verdict.

> [!question] Problem 2: Spot the flaw, then fix it  
> A student "proves" that the sum of two even integers is even: "Let $a=4$ and $b=6$. Then $a+b=10=2\cdot 5$, which is even. So it works for all even integers."  
> (a) Why does this fail as a proof?  
> (b) Write a correct proof with a reason beside each line.

> [!check]- Answer & Why  
> **(a)** The claim is a "for all" claim. One example covers only the numbers tried, so it cannot establish the claim for every even integer. (It would be fine as a *counterexample* to a false claim, but not as a proof of a true one.)
>
> **(b)** Let $a$ and $b$ be arbitrary even integers.
>
> 1. $a=2j$ for some integer $j$. *(definition of even)*
> 2. $b=2k$ for some integer $k$. *(definition of even, with a fresh letter)*
> 3. $a+b=2j+2k$. *(substitute lines 1 and 2)*
> 4. $a+b=2(j+k)$. *(factor out the common $2$)*
> 5. $j+k$ is an integer. *(integers combine to integers)*
> 6. So $a+b$ is even. *(it has the form $2\cdot$ integer, which is the definition of even)*
>
> The fresh letters $j$ and $k$ keep the proof general. The conclusion appears only on the last line. Line 5 is the reason that makes line 6 legal.

> [!question] Problem 3: Statement or not? True or false?  
> Work in the integers. Decide whether each is a statement. If it is, decide whether it is true or false and justify briefly.  
> (i) $x+3=7$  
> (ii) For every integer $x$, $x+3=7$.  
> (iii) There exists an integer $x$ such that $x+3=7$.  
> (iv) There exists an integer $x$ such that $x+1=x$.

> [!check]- Answer & Why  
> **(i)** Not a statement. It is an open sentence, because $x$ is unfixed and so there is no truth value yet.
>
> **(ii)** A statement, and **false**. A "for all" claim is broken by one failure. The counterexample is $x=0$, since $0+3=3\neq 7$.
>
> **(iii)** A statement, and **true**. A "there exists" claim needs one success: $x=4$ works, since $4+3=7$. In solution-set language, the solution set of $x+3=7$ is $\{4\}$, which is non-empty.
>
> **(iv)** A statement, and **false**. As a statement, $x+1=x$ is false for *every* integer, so its solution set is $\varnothing$ and no number can serve as a success. Note that (ii) and (iii) have the same open sentence inside but opposite verdicts, because the quantifier changed what counts as a win.

> [!question] Problem 4: Directions and a direct-proof result  
> In the chapter you proved: "If $a$ and $b$ are odd integers, then $a+b$ is even."  
> (a) Write the converse. Is it true? Test it with $a=2$, $b=4$.  
> (b) Write the contrapositive in words. Does it need its own proof?  
> (c) A student writes $a+b=2k+1+2m+1=2k+2m+2=2(k+m+1)$ as one chain of equal signs. Is the chain legitimate?

> [!check]- Answer & Why  
> **(a)** The converse is "If $a+b$ is even, then $a$ and $b$ are odd." It is **false**. With $a=2$ and $b=4$, the if-part is true ($a+b=6$ is even) but the then-part is false (neither number is odd). That is the broken row. The proof only covered one direction, so equivalence would need the converse checked separately.
>
> **(b)** Contrapositive: "If $a+b$ is *not* even (that is, odd), then $a$ and $b$ are not both odd." It always agrees with the original, because the $P$-region sits inside the $Q$-region. So once the original is proved, the contrapositive follows without a new proof.
>
> **(c)** Yes. A chain of equal signs is one claim that every entry has the same value, and each link here is a true equality (substitute definitions, regroup, factor out $2$). The chain is legitimate only if every link is true, which is the property the student's chain has and the earlier $3+4=7+2=9$ chain lacks. For the proof, each link would still get its stated reason beside it.

### Novel Transfer Challenge

> [!question] The "threeish" numbers  
> Call an integer $n$ **threeish** if $n=3k$ for some integer $k$. (So $6$ and $-9$ and $0$ are threeish. $7$ is not.) A classmate claims:
>
> **Claim:** For all integers $a$ and $b$, if $a$ and $b$ are both threeish, then $a+b$ is threeish.
>
> (a) Is this a "for all" or a "there exists" claim? Why would checking $a=3,b=6$ and $a=9,b=12$ not settle it?  
> (b) Prove it, with a reason beside each line.  
> (c) Write the converse and decide whether it is true. If it is false, give a counterexample and say which row of the implication it lands in.  
> (d) Over the integers, are the equations $3x=12$ and $x=4$ equivalent? Are $3x=12$ and $x^2=16$ equivalent? Explain using solution sets and arrow directions.

> [!check]- Answer & Why  
> **(a)** It is a **"for all"** claim, because it must hold for *every* pair of threeish integers. The two examples cover only the pairs tried. A true claim of this kind needs a reason that covers every pair, which only a proof provides.
>
> **(b)** Let $a$ and $b$ be arbitrary threeish integers.
>
> 1. $a=3j$ for some integer $j$. *(definition of threeish)*
> 2. $b=3k$ for some integer $k$. *(definition, with a fresh letter)*
> 3. $a+b=3j+3k$. *(substitute)*
> 4. $a+b=3(j+k)$. *(factor out the common $3$)*
> 5. $j+k$ is an integer. *(integers combine to integers)*
> 6. So $a+b$ is threeish. *(it has the form $3\cdot$ integer, which matches the definition)*
>
> This follows the same pattern as the even-sum proof: unpack with fresh letters, justify each algebra step, then repack into the exact form the definition asks for.
>
> **(c)** The converse is "If $a+b$ is threeish, then $a$ and $b$ are both threeish." It is **false**. Take $a=1$ and $b=2$. Then $a+b=3$ is threeish (if-part true), but neither $1$ nor $2$ is threeish (then-part false). This lands in the broken row. So the original and its converse disagree, and the proof above does not give equivalence.
>
> **(d)** The solution set of $3x=12$ is $\{4\}$, and the solution set of $x=4$ is also $\{4\}$. Same set, so they are **equivalent**. The solution set of $x^2=16$ is $\{4,-4\}$, which differs from $\{4\}$, so $3x=12$ and $x^2=16$ are **not** equivalent. The arrow $3x=12 \Rightarrow x^2=16$ holds, because $\{4\}$ sits inside $\{4,-4\}$. The reverse arrow fails, with $x=-4$ as the counterexample. This is the same pattern as the converse in (c): a one-way implication gives a subset, and equivalence needs both directions.
