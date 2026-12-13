## Chapter 10 Synthesis: Weighted Shortest Paths

This chapter builds one idea in three steps. First, relaxation can only lower an estimate and can never push it below the true distance. Second, Dijkstra picks a clever relaxation order that works when no edge is negative. Third, Bellman-Ford relaxes every edge repeatedly, which handles negative edges and can also detect negative cycles.

### Cross-Unit Mental Model Map

```mermaid
graph TD
    A["Path weight and true distance δ(s,v)"] --> B["Estimates d[v]: d[s]=0, all others start at ∞"]
    B --> C["Relaxation: if d[u]+w < d[v], lower d[v]"]
    C --> D["Invariant: d[v] is never below δ(s,v)"]
    D --> E["Open question: which relaxation order makes d exact?"]
    E --> F["Dijkstra: settle the smallest estimate, then relax its edges"]
    E --> G["Bellman-Ford: relax every edge, repeat V-1 passes"]
    F --> H{"Are all edge weights non-negative?"}
    H -->|"Yes"| I["No hidden cheaper route, so settled d equals δ. Cost O((V+E) log V)"]
    H -->|"No"| J["A negative edge can reveal a cheaper route after a vertex is settled"]
    J --> G
    G --> K["Dynamic programming: D_k(v) = cheapest walk using at most k edges"]
    K --> L["No reachable negative cycle, so V-1 passes suffice. Cost O(VE)"]
    G --> M{"Does pass number V still change something?"}
    M -->|"Yes"| N["A negative cycle is reachable from the source"]
    M -->|"No"| L
```

### Side-by-Side Discrimination Table

| Question | Fewest edges (the tempting shortcut) | Dijkstra | Bellman-Ford |
| --- | --- | --- | --- |
| What does it minimize? | Number of edges, not weight | Total path weight | Total path weight |
| Negative edges allowed? | Not relevant, since weights are ignored | **No.** It can settle a vertex too early | **Yes** |
| Core idea | Count hops | Greedy: settle the smallest estimate, then relax its edges | Dynamic programming: allow 1 edge, then 2, then 3, and so on |
| Why it is correct | Only correct when all weights are 1 | Smallest estimate plus non-negative weights means no cheaper hidden route | Shortest simple paths have at most V−1 edges, so V−1 passes cover them |
| Running time | Not a weighted algorithm | O((V+E) log V) with a binary heap | O(VE) |
| Negative cycle | Not applicable | Gives wrong answers silently | Detected: pass V still changes an estimate |
| Typical failure | Picks the 2-hop path that costs 7 over the 3-hop path that costs 4 | Reports a final answer that is too large when a negative edge exists | Slower than needed when all weights are non-negative |
| Use it when... | All weights equal 1 | Weights are all ≥ 0 (roads, distances, times) | Some weights are negative, or you must check for negative cycles |

**Two facts apply to every algorithm in this chapter.** Relaxation never undershoots, so $d[v]\ge\delta(s,v)$ always holds. A negative cycle reachable from the source makes $\delta$ undefined, while one the source cannot reach is harmless.

### Interleaved Practice Set

> [!question] Problem 1: Trace and Compare  
> A directed graph has these edges: s→a (4), s→b (1), b→a (2), a→t (1), b→t (6).  
> (a) Run Dijkstra from s. Write the estimates $d[a], d[b], d[t]$ after each vertex is settled.  
> (b) Which path to t has the fewest edges, and what does it weigh? How does it compare with the shortest path?  
> (c) At one moment $d[t]=7$. Is that a true distance? What does the invariant say about it?

> [!check]- Answer & Why  
> (a) Start with $d[s]=0$ and the rest at ∞.
>
> - Settle s: $d[a]=4$ and $d[b]=1$.
> - Settle b (the smallest estimate, 1): $d[a]=\min(4,1+2)=3$ and $d[t]=1+6=7$.
> - Settle a (3): $d[t]=\min(7,3+1)=4$.
> - Settle t: final answers are $d[a]=3$, $d[b]=1$, $d[t]=4$.
>
> (b) The fewest-edge path is s→b→t with 2 edges, but it weighs 7. The shortest path is s→b→a→t with 3 edges, weighing 4. Fewest edges is not the same as smallest weight unless every weight is 1.
>
> (c) No. $d[t]=7$ was only an upper bound, and it was lowered to 4 later. The invariant promises $d[t]\ge\delta(s,t)=4$, so 7 is allowed but not final. An estimate is final only when its vertex is settled.

> [!question] Problem 2: A Tempting Fix, and What It Costs  
> A road network has V = 1000 intersections and E = 5000 roads. Every road has a non-negative length.  
> (a) Roughly how many basic steps do Dijkstra with a binary heap and Bellman-Ford each take? Use $\log_2 1000\approx 10$ and ignore constants.  
> (b) A new "toll rebate" makes one road weigh −2. A friend suggests adding 2 to every weight so all weights are non-negative, then running Dijkstra. Test this on s→t (2), s→m (3), m→t (−2). Does it work?  
> (c) What should you do instead?

> [!check]- Answer & Why  
> (a) Dijkstra takes about $(V+E)\log V = 6000\times 10 = 60{,}000$ steps. Bellman-Ford takes about $V\cdot E = 5{,}000{,}000$ steps, roughly 80 times more. With all weights non-negative, Dijkstra is the better choice.
>
> (b) No. In the original graph, s→m→t weighs $3+(-2)=1$ and s→t weighs 2, so the shortest path goes through m. After adding 2 to every edge, s→t = 4, s→m = 5 and m→t = 0, so s→m→t weighs 5 and the direct edge now wins. The shift changes the answer because paths with different numbers of edges receive different total increases.
>
> (c) Use Bellman-Ford, which accepts negative edges. You pay the higher $O(VE)$ cost, but the answer is correct.

> [!question] Problem 3: The Walk-Length Table  
> Edges: s→a (4), s→b (5), b→a (−2), a→c (3). There are V = 4 vertices.  
> (a) Fill in $D_k(v)$ for k = 0, 1, 2, 3 for the vertices a, b, c, using $D_k(v)=\min\big(D_{k-1}(v),\ \min_{(u,v)}[D_{k-1}(u)+w(u,v)]\big)$.  
> (b) How many passes does Bellman-Ford need, and what should an extra pass V show here?  
> (c) What would Dijkstra report for c, and why is it wrong?

> [!check]- Answer & Why  
> (a) At k = 0, $D_0(s)=0$ and everything else is ∞.
>
> - k = 1: $a=4$, $b=5$, $c=\infty$.
> - k = 2: $a=\min(4,\ D_1(b)-2)=3$ and $c=D_1(a)+3=7$. Vertex b stays 5.
> - k = 3: $c=\min(7,\ D_2(a)+3)=6$. The values a = 3 and b = 5 do not change.
>
> The final distances are $\delta(a)=3$, $\delta(b)=5$, $\delta(c)=6$.
>
> (b) It needs V − 1 = 3 passes. Pass 4 (= V) should change nothing, which confirms there is no reachable negative cycle. The path to c has 3 edges (s→b→a→c), so it genuinely needed all 3 passes.
>
> (c) Dijkstra settles s, then a with estimate 4, which relaxes c to 7. Then it settles b (5), which would lower a to 3. But a is already settled, so Dijkstra never updates a or c and reports $d[c]=7$. The true answer is 6. A negative edge broke the "no hidden cheaper route" argument.

> [!question] Problem 4: Which Cycles Matter?  
> Vertices: S, a, b, x, y (V = 5). Edges: S→a (2), a→b (1), b→a (−3), x→y (1), y→x (−5).  
> (a) Does pass 5 of Bellman-Ford from S still change something?  
> (b) For each of a, b, x and y, is $\delta(S,\cdot)$ well-defined?  
> (c) Does the cycle x↔y affect the algorithm?

> [!check]- Answer & Why  
> (a) Yes. The cycle a→b→a weighs $1+(-3)=-2$ and S can reach it, so each trip around lowers $d[a]$ and $d[b]$ again. Pass V changing something is the detection signal.
>
> (b) $\delta(S,a)$ and $\delta(S,b)$ are not well-defined, because walks can loop forever and keep getting cheaper. For x and y, no path from S exists, so $\delta=\infty$, which is well-defined.
>
> (c) No. $d[x]$ and $d[y]$ stay ∞, and ∞ plus a weight is never smaller than ∞, so no relaxation fires there. A negative cycle the source cannot reach is harmless.

### Novel Transfer Challenge

> [!question] Spotting a Money Machine  
> A currency exchange board lists these rates (one unit of the first currency buys this many units of the second): USD→EUR = 2, EUR→GBP = 3, GBP→USD = 0.2. A trader wonders whether going around the loop USD→EUR→GBP→USD can end with more money than they started with.
>
> Hint: logarithms turn multiplication into addition, and $-\ln(\text{rate})$ is the weight to use.  
> (a) Compute the product of the rates around the loop. Does the trader gain money?  
> (b) Turn each rate into an edge weight $-\ln(\text{rate})$. What is the total weight of the loop, and what kind of structure is it in the shortest-path vocabulary of this chapter?  
> (c) Some weights are negative, so which algorithm should the trader use on a board with V currencies and E rates? How would they detect an arbitrage loop, and what is the cost?  
> (d) Why is Dijkstra the wrong tool here?

> [!check]- Answer & Why  
> (a) $2\times 3\times 0.2=1.2>1$, so each trip around the loop turns 1 unit into 1.2 units, a 20% gain.
>
> (b) The weights are $-\ln 2\approx -0.693$, $-\ln 3\approx -1.099$ and $-\ln 0.2\approx +1.609$. The total is about $-0.182=-\ln 1.2$, which is negative. A gain loop is a **negative cycle**. The logarithm is what makes this work: a product of rates greater than 1 becomes a sum of weights below 0.
>
> (c) Use **Bellman-Ford**, which allows negative edges. Run V − 1 passes, then one more pass. If pass V still lowers any estimate, a negative cycle is reachable, so an arbitrage loop exists. The cost is $O(VE)$. To make sure every loop is reachable, start from a helper source with a weight-0 edge to every currency.
>
> (d) Dijkstra needs non-negative weights, and here the profitable exchanges are exactly the negative edges. It would settle vertices too early and silently give wrong answers. It also has no way to report a negative cycle, which is the very thing the trader is searching for.
