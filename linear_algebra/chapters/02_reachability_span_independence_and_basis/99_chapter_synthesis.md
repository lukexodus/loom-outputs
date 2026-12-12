## Chapter 2 Synthesis: Reachability: Span, Independence, and Basis

This chapter keeps asking two questions about a set of arrows: **what can I reach**, and **is there only one way to get there?** Span answers the first. For a target you can reach, independence settles the second.

### Cross-Unit Mental Model Map

```mermaid
graph TD
    A["Vectors with n components"] --> B["Linear combinations: choose weights"]
    B --> C["Span: everything reachable from the origin"]
    A --> D["Keep-or-drop sweep"]
    D -->|"already buildable"| E["Redundant: span unchanged"]
    D -->|"not buildable"| F["Kept: span grows by one dimension"]
    E --> G["Original set is dependent"]
    F --> H["Kept vectors are independent"]
    H --> I["Basis of their span"]
    C --> I
    I --> J["Unique coordinates for each reachable target"]
    I --> K["Dimension: number of basis vectors"]
    G --> L["Reachable targets have many recipes"]
    C --> M["Target outside the span: no recipe"]
    M --> N["Certificate: inconsistent equations or witness"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when | Use the second when | Failure mode |
| --- | --- | --- | --- |
| **Linear combination** vs **span** | You mean one point built from chosen weights | You mean the set of all such points | Treating one successful combination as a description of the whole reach |
| **Span** vs **basis** | You ask what is reachable | You want an independent set that reaches it with no waste | Calling any spanning set a basis |
| **Independent** vs **spanning** | You ask whether any vector is redundant | You ask whether every target in a stated space is reachable | One nonzero vector in the plane is independent but does not span it |
| **Dependent** vs **unreachable** | You are describing the set of vectors | You are describing a particular target | Assuming a dependent set cannot reach anything |
| **Independent** vs **perpendicular** | You need unique recipes | You want the dot-product shortcut (this also needs unit length) | Using the shortcut on tilted vectors |
| **Weights** vs **coordinates** | Any combination, possibly one of many | The weights relative to an ordered basis, which are unique | Writing "the coordinates" for a dependent set |
| **Redundancy** vs **falling short** | Some vector adds nothing new | Fewer than $n$ independent directions remain in $n$-space | With 4 vectors in 3D, one can be redundant while the rest still span everything |

The last row sharpens a boundary condition from the 3D unit. A redundancy proves the vectors fall short when you have **at most $n$** of them in $n$-space. With more than $n$, finish the sweep before deciding.

### Interleaved Practice Set

> [!question] Problem 1  
> Let $\mathbf v_1=(1,0,2)$, $\mathbf v_2=(0,1,-1)$, $\mathbf v_3=(2,3,1)$, $\mathbf v_4=(1,1,0)$. A classmate says, "$\mathbf v_3$ is redundant, so these cannot fill 3D space." Are they right?

> [!check]- Answer & Why  
> **No.** Run the keep-or-drop sweep.
>
> - Keep $\mathbf v_1$ and $\mathbf v_2$, since neither is a multiple of the other.
> - Drop $\mathbf v_3$, because $\mathbf v_3=2\mathbf v_1+3\mathbf v_2$.
> - Test $\mathbf v_4$: $a\mathbf v_1+b\mathbf v_2=(a,\,b,\,2a-b)$. Matching $(1,1,0)$ forces $a=b=1$, but then the third component is $1$, not $0$. Keep $\mathbf v_4$.
>
> Three vectors are kept, so the dimension is $3$ and the span is all of 3D. The set of four is dependent **and** spanning.

> [!question] Problem 2  
> Let $\mathbf b_1=(2,1)$, $\mathbf b_2=(-1,1)$ and $\mathbf v=(4,5)$. Someone computes $\mathbf v\cdot\mathbf b_1=13$ and $\mathbf v\cdot\mathbf b_2=1$, then reports $[\mathbf v]_B=(13,1)$. Check the claim and find the correct coordinates.

> [!check]- Answer & Why  
> **The claim fails the substitution check:** $13\mathbf b_1+1\mathbf b_2=(25,14)\ne(4,5)$.
>
> The shortcut needs perpendicular unit vectors. Here $\mathbf b_1\cdot\mathbf b_2=-1$, and neither vector has length $1$.
>
> The vectors are not multiples of each other, so they form a basis. Solve $2c_1-c_2=4$ and $c_1+c_2=5$. Adding gives $c_1=3$, so $c_2=2$.
>
> $[\mathbf v]_B=(3,2)$, and $3(2,1)+2(-1,1)=(4,5)$.

> [!question] Problem 3  
> Let $\mathbf a=(3,k)$ and $\mathbf b=(6,4)$.
>
> 1. For which $k$ is the pair dependent?
> 2. At that $k$, can you reach $(9,6)$? In how many ways?
> 3. At that $k$, can you reach $(1,0)$?

> [!check]- Answer & Why
>
> 1. $\mathbf b=2\mathbf a$ requires $4=2k$, so $k=2$.
> 2. Yes, in infinitely many ways. $s(3,2)+t(6,4)=(9,6)$ only requires $s+2t=3$. For example, $(s,t)=(3,0)$ or $(1,1)$.
> 3. No. Every combination has the form $(3m,2m)$. A second component of $0$ forces $m=0$, which gives $(0,0)$.
>
> Dependence does not decide whether a target is reachable. It means that **if** a target is reachable, its recipe is not unique.

> [!question] Problem 4  
> Let $\mathbf u=(1,1,0)$ and $\mathbf w=(0,1,1)$. Decide whether $(2,5,3)$ and $(2,1,3)$ are in their span, and give a certificate for each. You may test the vector $\mathbf n=(1,-1,1)$.

> [!check]- Answer & Why  
> **$(2,5,3)$ is in the span.** The certificate is the recipe $2\mathbf u+3\mathbf w=(2,5,3)$.
>
> **$(2,1,3)$ is outside it.** First, $\mathbf n\cdot\mathbf u=0$ and $\mathbf n\cdot\mathbf w=0$, so every combination of $\mathbf u,\mathbf w$ also has dot product $0$ with $\mathbf n$. But $\mathbf n\cdot(2,1,3)=4\ne0$.
>
> A reachable target is certified by weights. An unreachable one can be certified by a witness.

### Novel Transfer Challenge

> [!question] The smoothie bar  
> A shop blends three premixes. Each scoop is listed as (sugar g, acid g, fibre g):
>
> $$
> P=(2,1,1),\quad Q=(1,2,1),\quad R=(4,5,3)
> $$
>
> Scoop amounts can be fractions but **cannot be negative**. Customers order $T=(7,8,5)$, $U=(5,1,2)$ and $V=(3,3,3)$.
>
> 1. How many genuinely different premixes does the shop have?
> 2. Which orders can be made?
> 3. The owner adds pure fibre, $S=(0,0,1)$. Which failed orders does this fix?

> [!check]- Answer & Why  
> **1. Two.** $R=P+2Q$, so $R$ adds convenience but no new direction. The span is a plane in 3D.
>
> **2. Only $T$.**
>
> - $T=2P+3Q$, with nonnegative scoops. Because the set including $R$ is dependent, there are other recipes, such as $P+Q+R$.
> - $U=3P-Q$ is in the span but needs negative scoops. Using $R$ does not help: the general recipe has $Q$ amount $b=-1-2c$, where $c\ge0$ is the amount of $R$. So $b$ is always negative.
> - $V$ is outside the span. The witness $\mathbf n=(-1,-1,3)$ gives $0$ against $P$ and $Q$, but $\mathbf n\cdot V=3\ne0$.
>
> **3. It fixes $V$ but not $U$.**
>
> - $V=P+Q+S$, all nonnegative.
> - $\{P,Q,S\}$ is a basis of 3D, so $U$ has exactly one recipe in it: $(3,-1,0)$. It still needs a negative scoop. Keeping $R$ as well changes nothing, since $\mathbf n\cdot U=0$ while $\mathbf n\cdot S=3$ forces the amount of $S$ to be zero.
>
> **The synthesis:** "in the span" is a statement about **any** real weights. A real-world limit such as no negative scoops is an extra condition, so check it after solving.
