## Chapter 0 Synthesis: Numbers and Code You Will Reason With

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Name the group<br/>part ÷ whole"] --> B["State chances<br/>out of 1,000"]
    A --> C["Weighted mean<br/>value × proportion, then add"]
    D["Change as a multiplier<br/>m = 1 + r"] --> E["Compounding<br/>factors multiply in sequence"]
    E --> F["Per-step factor<br/>nth root of end ÷ start"]
    E --> G["Variables and loops<br/>set once, update each turn"]
    B --> H["Chance in code<br/>draw, test against weight"]
    H --> I["One run<br/>one possible result"]
    G --> I
    I --> J["Function + list + loop<br/>thousands of runs"]
    J --> K["Histogram<br/>common and rare results"]
    C --> L["Mean, median, extremes<br/>each answers its own question"]
    K --> L
    E --> M["Gains and losses that multiply<br/>mean and median can split"]
    M --> L
    L --> N["Ask: what rules made these numbers,<br/>and out of how many?"]
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure if you swap them |
| --- | --- | --- | --- |
| **A:** share of flooded who are uninsured **B:** share of uninsured who are flooded | You start from flooded households | You start from uninsured households | You answer a different question |
| **A:** adding changes **B:** multiplying factors | Each change is a fixed amount | Each change is a proportion of the current value | A 50% loss and a 50% gain look like they cancel |
| **A:** average of the yearly changes **B:** per-step factor | You are describing the listed changes themselves | You want the steady factor that reaches the same end value | You overstate growth when changes swing up and down |
| **A:** mean **B:** median | You care about the total shared across cases | You care about the middle case | A huge value inflates the "typical" result, or a ruinous loss stays hidden |
| **A:** plain mean of group values **B:** weighted mean | Groups are the same size | Groups are different sizes | A tiny group counts as much as a large one |
| **A:** `=` **B:** `==` | You are storing a value | You are testing whether two values are equal | The code fails or you misread what it does |
| **A:** weight **B:** estimate | You mean the chance you typed into the program | You mean the proportion one simulation produced | You treat a lucky run as the rule |
| **A:** one run **B:** many runs | You want to trace the mechanics | You want to see which results are common or rare | One story gets mistaken for the whole spread |

### Interleaved Practice Set

> [!question] Problem 1: The flood report  
> A town has 2,000 households. A flood hit 300 of them. In the whole town, 400 households are uninsured, and 120 of those were flooded. Each flooded household lost $50,000. The others lost nothing.
>
> 1. What percentage of flooded households were uninsured?
> 2. What percentage of uninsured households were flooded?
> 3. Out of 1,000 households, how many were both flooded and uninsured?
> 4. What are the mean and median loss per household?

> [!check]- Answer & Why
>
> 1. $120 / 300 = 40\%$. The group is flooded households.
> 2. $120 / 400 = 30\%$. The part is the same, but the group changed.
> 3. $120 / 2{,}000 = 0.06$, or **60 out of 1,000**.
> 4. The proportion flooded is $300 / 2{,}000 = 0.15$. The weighted mean is $0.15 \times 50{,}000 + 0.85 \times 0 = \$7{,}500$. The median is **$0**, because more than half the households lost nothing.
>
> No household lost $7,500. The mean describes the total shared out, while the median hides the $50,000 losses. Report both, along with the 300 out of 2,000.

> [!question] Problem 2: The memo and the loop  
> Predict the output before reading on.
>
> 
>
```python
value = 1000
for year in range(1, 5):
    if year == 2:
        m = 0.5
    else:
        m = 1.2
    value = value * m
print(value)
```
>
> A memo says, "The average yearly change was +2.5%, so we are ahead."
>
> 1. What prints?
> 2. Is the memo's average correct? Is its conclusion?
> 3. What gain is now needed to get back to 1,000?
> 4. What would print if `value = 1000` were the first line inside the loop?

> [!check]- Answer & Why
>
> 1. The values run 1,200 → 600 → 720 → 864, so it prints `864.0`.
> 2. The average is correct: $(20 - 50 + 20 + 20) / 4 = 2.5\%$. The conclusion is wrong, because the value fell. The per-step factor is $(864 / 1000)^{1/4} \approx 0.964$, about **−3.6% per year**.
> 3. $1000 / 864 \approx 1.157$, a gain of about **15.7%**.
> 4. `1200.0`. Each turn would reset the value, so only the last multiplier would survive.

> [!question] Problem 3: Heads you grow
>
> 
>
```python
import random

def one_run():
    wealth = 100
    for turn in range(1, 11):
        draw = random.random()
        if draw < 0.5:
            wealth = wealth * 1.5
        else:
            wealth = wealth * 0.6
    return wealth
```
>
> A colleague says, "The mean multiplier is $0.5 \times 1.5 + 0.5 \times 0.6 = 1.05$, so a typical run grows."
>
> 1. Test the claim using one win and one loss.
> 2. You call `one_run()` 10,000 times. Would you expect the mean or the median to be higher?
> 3. You try only 100 runs and never see 10 wins. Is 10 wins impossible?

> [!check]- Answer & Why
>
> 1. $1.5 \times 0.6 = 0.9$. One win and one loss shrinks wealth by 10%, so the claim fails.
> 2. The **mean** will be higher. A run with 5 wins and 5 losses ends at $100 \times 0.9^5 \approx 59$, which is also the median of the coded rules. The mean of those rules is $100 \times 1.05^{10} \approx 163$, pulled up by rare, very large results. A simulated mean will wobble around that figure.
> 3. No. Ten wins has a chance of 1 in 1,024, so 100 runs can easily miss it. The highest value you saw is not a guaranteed limit.

> [!question] Problem 4: "It never fails"
>
> 
>
```python
import random

failures = 0
for trial in range(1, 51):
    draw = random.random()
    if draw < 0.02:
        failures = failures + 1
print(failures / 50)
```
>
> The program prints `0.0`. An intern writes, "The failure rate is zero."
>
> 1. State the weight as a count out of 1,000.
> 2. What can the intern honestly report?
> 3. How would you find out how often a 50-trial run shows no failures?

> [!check]- Answer & Why
>
> 1. **20 out of 1,000.**
> 2. "0 failures out of 50 trials in one run." The weight in the code is still 0.02, so zero in a short run does not mean impossible.
> 3. Put the 50 trials in a function that returns `failures`. Call it thousands of times, keep the results in a list, and count the zeros. You should find roughly **364 out of 1,000 runs** with no failures, so the intern's result is quite ordinary.

### Novel Transfer Challenge

> [!question] The beekeeper's two sites  
> A beekeeper starts with 100 colonies (treat fractions of a colony as allowed). She plans for 10 years.
>
> - **Hill site:** colonies multiply by 1.15 every year.
> - **Valley site:** each year, with chance 0.8 they multiply by 1.4, and with chance 0.2 they multiply by 0.5.
>
> A brochure says, "The Valley averages +22% a year against the Hill's +15%. Choose the Valley."
>
> She also has a rule: if she ever drops **below 80 colonies**, she must close.
>
> 1. Check the +22%. Then compare the Hill with a Valley decade of 8 good years and 2 bad ones.
> 2. What gain would repair one bad year?
> 3. Out of 1,000 beekeepers choosing the Valley, at least how many would you expect to close? Why does the order of years matter?
> 4. Describe how you would simulate the proportion who ever have to close.

> [!check]- Answer & Why  
> **1. The average is right, but it does not settle the choice.**  
> The mean multiplier is $0.8 \times 1.4 + 0.2 \times 0.5 = 1.22$.
>
> - Hill: $100 \times 1.15^{10} \approx 405$
> - Valley, 8 good and 2 bad: $100 \times 1.4^8 \times 0.5^2 \approx 369$
>
> The 8-and-2 result is the median of the Valley rules, and it trails the Hill. The Valley's mean is far higher, $100 \times 1.22^{10} \approx 730$, because a few lucky decades are very large.
>
> **2.** $1 / (1 - 0.5) = 2$, so she needs a **100% gain**, not 50%.
>
> **3.** At least about **200 out of 1,000**, because a bad first year takes 100 down to 50 and closes the business. Other sequences add more closures. A bad year after several good ones may leave her above 80, while the same bad year at the start does not. Later good years cannot help a business that has closed.
>
> **4.** Track whether the floor was ever crossed, not just the final count:
>
> 
>
```python
import random

def ever_closes():
    colonies = 100
    closed = 0
    for year in range(1, 11):
        draw = random.random()
        if draw < 0.8:
            m = 1.4
        else:
            m = 0.5
        colonies = colonies * m
        if colonies < 80:
            closed = 1
    return closed

total = 0
for run in range(1, 10001):
    total = total + ever_closes()
print(total / 10000)
```
>
> **Decision reading:** the Hill never closes under these rules. The Valley offers a higher mean at the price of a real chance of ruin. Before choosing, ask where the 0.8, 1.4 and 0.5 came from, since the simulation only shows what those rules imply.

**Next Steps:** Redo any problem you missed from a blank page. For each number you report, say which group it is out of, which "average" it is, and what rules produced it.
