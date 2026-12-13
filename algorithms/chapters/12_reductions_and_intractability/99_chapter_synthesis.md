## Chapter 12 Synthesis: Reductions and Intractability

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    OPT["Optimization problem"] -->|"add a threshold k"| DEC["Decision problem: yes or no"]
    DEC --> P["P: solvable in polynomial time, measured in bits"]
    DEC --> CERT["Certificate plus polynomial-time verifier"]
    CERT --> NP["NP: yes-instances have a checkable certificate"]
    P -->|"solver can ignore the certificate"| NP
    DEC -->|"monotone in k, so binary search"| OPT
    NP --> MEM["Obligation 1: membership in NP"]
    RED["Reduction A to B: polynomial map f, yes iff yes"] --> OBL["Three obligations: poly time, yes to yes, yes pulls back"]
    OBL --> FLOW["Hardness flows along the arrow: known-hard to new"]
    FLOW --> HARD["Obligation 2: hardness via a chain of reductions"]
    MEM --> NPC["NP-complete = in NP and NP-hard"]
    HARD --> NPC
    NPC --> GAD["Gadget reduction: 3-SAT to Independent Set"]
    GAD --> COMP["Complement trick: Independent Set to Vertex Cover"]
    NPC --> WC["Worst-case claim: not every instance is hard"]
```

**How to read the map:** The left side (decision problems, P, NP) gives you the *objects* you can classify. The middle (reductions) gives you the *tool* for comparing them. The right side (NP-completeness) is what you get when you combine a membership proof with a hardness proof built from a chain of reductions.

### Side-by-Side Discrimination Table

| Confusable pair | Use or read it as... | Use or read it as... | Typical failure mode |
| --- | --- | --- | --- |
| **P** vs **NP** | P: we can *find* the answer in polynomial time. | NP: we can *check* a yes-answer in polynomial time. | Reading "NP" as "not polynomial". NP contains P, because a solver can ignore the certificate. |
| **Polynomial** vs **pseudo-polynomial** | Polynomial: $O(N^c)$ where $N$ is the length of the input in **bits**. | Pseudo-polynomial: polynomial in the *numeric value* $W$, such as $\Theta(nW)$. | Treating $\Theta(nW)$ as polynomial. One extra bit doubles $W$, so the time is exponential in the bit length. |
| **Membership in NP** vs **hardness** | Membership: give a certificate and a polynomial-time verifier. | Hardness: reduce a known-hard problem to yours. | Believing "it's in NP" proves hardness. Easy problems are in NP too. |
| **NP-hard** vs **NP-complete** | NP-hard: every NP problem reduces to it. | NP-complete: NP-hard *and* in NP. | Skipping the verifier step in a proof, so only half of the definition is shown. |
| **$A \le_p B$** vs **$B \le_p A$** | $A \le_p B$: $A$ is no harder than $B$. Easy $B$ gives easy $A$. | $B \le_p A$: the opposite claim. | Reducing in the wrong direction. To show *your* problem is hard, reduce **known-hard → yours**. |
| **Forward** vs **backward** correctness | Forward: yes-instance of $A$ maps to a yes-instance of $B$. | Backward: *any* solution of $f(x)$ pulls back to a yes for $x$. | Proving only the forward half, or starting the backward proof from the solution you built forward. |
| **Independent set** vs **vertex cover** vs **clique** | Independent set $S$ in $G$ is the same as vertex cover $V\setminus S$, so $(G,k)\mapsto(G,n-k)$. | Independent set in $G$ is the same as clique in the complement graph (same $k$). | Mixing up $k$ and $n-k$, or forgetting that the complement graph changes the edges. |
| **Solving** vs **verifying** | Solving: may need to search $2^n$ candidates. | Verifying: checks one candidate. | Assuming "easy to verify" means "easy to solve". Whether a cleverer search exists is open. |
| **Worst-case** vs **every instance** | NP-complete: no known polynomial algorithm handles *all* inputs. | Many individual instances may still be easy. | Concluding that every instance of an NP-complete problem is intractable. |

### Interleaved Practice Set

> [!question] **Problem 1: The "polynomial" knapsack**  
> A friend says: "Knapsack has a dynamic-programming algorithm running in $\Theta(nW)$ time. That is clearly polynomial, so Knapsack is in P, and since Knapsack is NP-complete, P = NP!"  
> (a) Find the error in the claim about running time.  
> (b) Say how to turn Knapsack into a *decision* problem, and give a certificate a verifier could check.

> [!check]- Answer & Why  
> **(a)** Polynomial time is measured in the **bit length** of the input. The number $W$ takes only about $\log_2 W$ bits to write down. Adding one bit to $W$ doubles its value, so $\Theta(nW)$ doubles too. That is exponential in the bit length, so the algorithm is *pseudo-polynomial*, not polynomial. It does not place Knapsack in P, and it does not show P = NP.  
> **(b)** Add a threshold $k$ to the input and ask: "Is there a set of items with total weight at most $W$ and total value at least $k$?" The certificate is the list of chosen items. The verifier adds up the weights and values and compares them with $W$ and $k$, which takes polynomial time.

> [!question] **Problem 2: Which way does the arrow point?**  
> You have a new problem, *Exam Scheduling*, and you suspect it is hard. You design a polynomial-time translation that turns every Exam Scheduling instance into a 3-SAT instance, preserving yes/no answers in both directions. You announce: "Exam Scheduling is NP-complete!"  
> (a) What did you actually prove?  
> (b) What must you do instead to show hardness?  
> (c) Even with the right reduction, what else is needed for NP-*complete*?

> [!check]- Answer & Why  
> **(a)** You proved Exam Scheduling $\le_p$ 3-SAT. That says Exam Scheduling is *no harder than* 3-SAT: a fast 3-SAT solver would give a fast Exam Scheduling solver. It says nothing about Exam Scheduling being hard.  
> **(b)** Reverse the direction: build a polynomial-time map from **3-SAT (known hard) → Exam Scheduling (yours)**, then prove yes ⇒ yes and yes pulls back. Then a fast Exam Scheduling solver would give a fast 3-SAT solver, so Exam Scheduling is at least as hard.  
> **(c)** Membership in NP: give a certificate (a proposed schedule) and a polynomial-time verifier (check the constraints). Hardness and membership are separate obligations, and both are required.

> [!question] **Problem 3: Finding the best group with a yes/no solver**  
> A graph $G$ has $n = 15$ vertices. You own a black-box solver that answers only the *decision* question "Does $G'$ have a vertex cover of size at most $j$?" You want the size of the **largest independent set** in $G$.  
> (a) How do you use the solver to test "Does $G$ have an independent set of size at least $k$?"  
> (b) About how many solver calls are enough to find the maximum, and why does the search strategy work?  
> (c) If $G$ has a vertex cover of size 9, what can you say about its independent sets?

> [!check]- Answer & Why  
> **(a)** Use the complement trick: $S$ is independent in $G$ iff $V\setminus S$ is a vertex cover. So ask the solver about $(G,\ n-k) = (G,\ 15-k)$. This is a polynomial-time translation that preserves the answer in both directions.  
> **(b)** Subsets of an independent set are independent, so the yes/no answer is **monotone** in $k$: if size $k$ works, every smaller size works. That makes binary search valid. With the possible answers $0,\dots,15$, you need at most $\lfloor\log_2(15+1)\rfloor+1 = 5$ decision calls.  
> **(c)** A vertex cover of size 9 means its complement is an independent set of size $15-9 = 6$. So $G$ has an independent set of size 6. Whether a larger one exists would need a smaller vertex cover, which this fact alone does not show.

> [!question] **Problem 4: Breaking the gadget**  
> In the reduction from 3-SAT to Independent Set, each clause becomes a triangle on its literals, conflict edges join each literal to its negation in other clauses, and the target is $k = m$ (the number of clauses). For each change below, say what goes wrong.  
> (a) You delete the **conflict edges**.  
> (b) You delete the **triangle edges**.  
> (c) You set $k$ to something **smaller than $m$**.

> [!check]- Answer & Why  
> **(a) No conflict edges:** an independent set could pick $x$ in one clause and $\neg x$ in another. The graph would say yes even for a formula that forces $x$ true and also forces $x$ false. The "yes pulls back to yes" direction fails, because the picks no longer describe a consistent assignment.  
> **(b) No triangles:** an independent set of size $m$ could take two literals from one clause and none from another. Then some clause is not served, and the pulled-back assignment might not satisfy the formula. Again the backward direction fails.  
> **(c) Smaller $k$:** you would only need to serve *some* clauses, not all. The graph could say yes while the formula is unsatisfiable. Setting $k = m$ forces **every** clause to be served.  
> **Lesson:** each piece of the gadget protects one half of the two-way correctness proof.

### Novel Transfer Challenge

> [!question] **Cameras and Dinner Parties**  
> A city has intersections connected by streets, drawn as a graph. Two teams are working on it.
>
> - **Camera team:** "Can we place at most $j$ cameras on intersections so every street has a camera at one of its ends?"
> - **Party team:** "Among $n$ coworkers, some pairs dislike each other. Can we invite at least $k$ coworkers so that no invited pair dislikes each other?" (Treat each dislike as a street between two people.)
>
> The camera team has just bought a very fast solver for their decision question. A manager asks three things:  
> (a) Can the party team use it, and how?  
> (b) If the camera solver is fast *on every input*, what would that mean for 3-SAT and for the hardest problems in NP?  
> (c) A junior analyst says: "We reduced Camera Placement to 3-SAT, so Camera Placement is NP-complete." Evaluate this, and list what a correct proof would contain.

> [!check]- Answer & Why  
> **(a)** Yes. Party Invitation is Independent Set, and Camera Placement is Vertex Cover. Translate each party instance $(G,k)$ into the camera instance $(G,\ n-k)$. A set of $k$ mutually compatible coworkers exists iff the remaining $n-k$ people form a camera placement covering every dislike-street. The translation is polynomial, so a fast camera solver gives a fast party solver.  
> **(b)** Chain the reductions: 3-SAT → Independent Set (gadgets) → Vertex Cover (complement trick). Polynomial maps compose into polynomial maps, so a fast solver for every Camera Placement instance would give a fast solver for 3-SAT. Because 3-SAT is NP-complete, it would then give a fast solver for every problem in NP, so P = NP. This is why a polynomial-time camera solver on *all* inputs is not expected to exist. It also does not mean every individual city map is hard: NP-complete describes worst-case growth over all inputs.  
> **(c)** The direction is wrong. "Camera Placement ≤ 3-SAT" shows Camera Placement is *no harder than* 3-SAT, not that it is hard. A correct proof has two parts:
>
> 1. **Membership in NP:** the certificate is the list of camera locations, and the verifier checks, in polynomial time, that there are at most $j$ cameras and that every street has a camera at one end.
> 2. **Hardness:** reduce known-hard → yours, via the chain 3-SAT → Independent Set → Vertex Cover. Show the map is polynomial, yes maps to yes, and any camera placement of size $n-k$ pulls back to an independent set of size $k$ and then to a satisfying assignment.

**Next Steps:** Practice writing the seven-step NP-completeness checklist from memory for a new problem, such as Clique via the complement graph. Then review worst-case versus typical-case behavior of NP-complete problems.
