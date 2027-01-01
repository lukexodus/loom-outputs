## Chapter 1 Synthesis: Earth's Energy Balance Sheet

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    SUN["Sunlight beam, about 1361 W/m²"] -->|"disk catches, sphere shares: ÷ 4"| AVG["Average incoming, about 340 W/m²"]
    AVG -->|"fraction α"| REF["Reflected to space, never heats"]
    AVG -->|"fraction 1 − α"| ABS["Absorbed sunlight"]
    ABS --> NET{"Absorbed minus<br/>infrared out to space"}
    OUT["Infrared out to space"] --> NET
    NET -->|"positive: stored energy rises"| TEMP["Surface temperature"]
    NET -->|"negative: stored energy falls"| TEMP
    TEMP -->|"warmer glows harder"| IR["Surface infrared"]
    IR -->|"mostly absorbed"| AIR["Infrared-absorbing gases"]
    IR -->|"some passes through"| OUT
    AIR -->|"emits upward"| OUT
    AIR -->|"emits downward: internal transfer"| TEMP
```

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | Failure mode |
| --- | --- | --- | --- |
| **A:** 1361 W/m² vs **B:** 340 W/m² | The surface directly faces the Sun's beam, above the air | You are averaging over the whole globe, day and night | Mixing a beam value with global-average outflows |
| **A:** Reflected sunlight vs **B:** emitted infrared | Sunlight bounces off without being absorbed | Earth gives off energy because of its temperature | Saying bright surfaces "radiate heat away" when they reflect sunlight |
| **A:** Absorbed $S(1-\alpha)$ vs **B:** reflected $S\alpha$ | You want what enters the energy store | You want what leaves immediately | Multiplying by $\alpha$ to find heating |
| **A:** Imbalance vs **B:** stored energy | You want the rate of gain or loss (W/m²) | You want the amount held (J) | Expecting stored energy to fall as soon as a positive imbalance shrinks |
| **A:** Equilibrium temperature vs **B:** speed of approach | Absorbed power or infrared trapping changes where the system settles | The amount of material being warmed changes how long it takes | Claiming a deeper ocean changes the final temperature in this model |
| **A:** Surface budget vs **B:** planet budget | The boundary is the ground: count downward infrared | The boundary is the top of the atmosphere: count only what crosses it | Adding back radiation as new planetary income |
| **A:** Albedo change vs **B:** greenhouse gas change | The share of sunlight reflected changes | The ease with which infrared escapes changes | Treating every warming cause as "more sunlight absorbed" at the start |

### Interleaved Practice Set

> [!question] **1. The haze layer**  
> A planet with average incoming sunlight of 340 W/m² is balanced at an albedo of 0.30. A haze raises the albedo to 0.31.
>
> a) What is the imbalance just after the change?  
> b) What happens to temperature and emission next?  
> c) Would a planet with much more ocean to warm or cool end up at a different temperature?

> [!check]- Answer & Why  
> **a)** Before: $340 \times 0.70 = 238$ W/m² absorbed, so emission was also 238. After: $340 \times 0.69 = 234.6$ W/m². Emission has not changed yet, so the imbalance is $234.6 - 238 = -3.4$ W/m².
>
> **b)** Stored energy falls, the planet cools, and emission drops until it reaches 234.6 W/m². The deficit shrinks to zero.
>
> **c)** No. In this model, extra ocean makes the approach slower but leaves the equilibrium the same.
>
> Albedo rose by about 3.3%, but absorption fell by only about 1.4%. The two percentages are not interchangeable.

> [!question] **2. A world with one full layer**  
> A planet receives a beam of 2000 W/m², has an albedo of 0.50, and has one full infrared-absorbing layer. It is in a settled state. A student says: "The surface gives off 500 W/m², which equals the average incoming sunlight, so nothing is really reflected."
>
> Build the ledger and find the mistake.

> [!check]- Answer & Why  
> Average incoming is $2000 \div 4 = 500$ W/m². Half is reflected (250) and half is absorbed (250). Assume the layer lets all the sunlight through to the surface.
>
| Part | In | Out |
| --- | --- | --- |
| Surface | 250 sunlight + 250 downward infrared | 500 infrared |
| Layer | 500 from surface | 250 up + 250 down |
| Planet | 250 absorbed sunlight | 250 infrared to space |
>
> The two 500s match only by coincidence of these numbers. The surface's 500 includes 250 of returned infrared, which is an internal transfer. Reflection still removes 250 W/m².

> [!question] **3. The night-time argument**  
> Someone argues: "It is midnight here and the ground is cooling. No sunlight is coming in, but infrared is going out, so Earth's energy imbalance is negative right now." What is wrong?

> [!check]- Answer & Why  
> The boundary has shifted from the planet to one location. At your midnight, the other side of Earth is receiving sunlight. A planetary budget adds the flows over the whole globe.
>
> The local ground can lose energy while the planet as a whole gains it. The reverse can also happen. Local temperature change does not reveal the sign of the global imbalance.

> [!question] **4. Audit the ledger**  
> A report gives these global averages for a planet:
>
> - Income: absorbed sunlight 240, plus back radiation 330
> - Outflow: reflected sunlight 100, plus infrared to space 239
>
> The author concludes that the imbalance is $+231$ W/m². Correct it.

> [!check]- Answer & Why  
> There are two errors.
>
> - **Back radiation** starts and ends inside the planet, so it cannot change the planet's total store.
> - **Reflected sunlight** was subtracted twice, because "absorbed sunlight" already excludes it.
>
> The correct imbalance is $240 - 239 = +1$ W/m². The planet is slowly gaining energy. An equivalent ledger is incoming 340, minus reflected 100, minus emitted 239.

### Novel Transfer Challenge

> [!question] **Managing the planet Tessera**  
> Tessera has twice Earth's radius. The sunlight beam at its orbit is 1600 W/m², its albedo is 0.25, and satellites measure 290 W/m² of infrared leaving to space.
>
> Engineers propose brightening the clouds to raise the albedo to 0.30, "to bring the planet exactly into balance."
>
> a) Is Tessera warming or cooling now?  
> b) Does the proposal do what the engineers claim?  
> c) What albedo would balance the ledger at the present temperature?  
> d) How does Tessera's large radius affect your answers?

> [!check]- Answer & Why  
> **a)** Average incoming is $1600 \div 4 = 400$ W/m². Absorbed is $400 \times 0.75 = 300$ W/m². The imbalance is $300 - 290 = +10$ W/m², so it is **warming**.
>
> **b)** No. At $\alpha = 0.30$, absorbed is $400 \times 0.70 = 280$ W/m². The imbalance becomes $280 - 290 = -10$ W/m². The proposal overshoots, and the planet would cool until it emitted 280 W/m².
>
> **c)** Balance needs $400(1-\alpha) = 290$, so $\alpha = 0.275$. This assumes the change does not also alter how much infrared escapes. Real clouds affect both, so that assumption would need checking.
>
> **d)** The per-square-metre values are unchanged. A radius twice Earth's gives four times the surface area, so the same imbalance in W/m² means four times as many total watts as on an Earth-sized planet. It does not by itself mean faster warming, because there may also be more material to warm.

**Next Steps:** Redraw the concept map from memory, marking the planet's boundary. Then check that every arrow crossing it appears in your ledger and that no internal transfer does.
