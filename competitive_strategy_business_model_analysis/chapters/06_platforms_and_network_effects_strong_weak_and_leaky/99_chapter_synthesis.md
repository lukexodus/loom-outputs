## Chapter 6 Synthesis: Platforms and Network Effects: Strong, Weak, and Leaky

### Cross-Unit Mental Model Map

Read from top to bottom. Each diamond is a test to run before believing that "network effects" protect a business.

```mermaid
flowchart TD
    A["Cold start: why would the first user join?"] --> B["Early users arrive"]
    B --> C{"Do added users change value for others?"}
    C -- "No" --> D["User growth only: no network effect"]
    C -- "Yes, for the worse" --> E["Negative effect, such as crowding"]
    C -- "Yes, for the better" --> F["Positive effect: same-side or cross-side"]
    F --> G{"Who does this user need, and where are they?"}
    G -- "Nearby" --> H["Local: a rival can enter one area at a time"]
    G -- "Across places" --> I["Global: a rival needs broader coverage"]
    H --> J{"Does one more user still add much?"}
    I --> J
    J -- "No" --> K["Saturation: small gap between leader and rival"]
    J -- "Yes" --> L{"Can users cheaply use a rival too, or skip the app?"}
    L -- "Yes" --> M["Leak: pressure on commission"]
    L -- "No" --> N{"Is the smallest useful network costly to rebuild?"}
    N -- "No" --> O["Weaker protection"]
    N -- "Yes" --> P["Possible moat: still name a kill condition"]
    P --> Q["Market may tip if users also want little difference"]
    E --> O
    K --> O
    M --> O
```

The key idea is that **a network effect is a benefit, while a moat needs a barrier**. A platform can pass the first test and fail every test after it.

### Side-by-Side Discrimination Table

| Confusable pair | Use A when | Use B when | What goes wrong if you mix them up |
| --- | --- | --- | --- |
| **A:** User growth **B:** Network effect | More people are signing up | Those people change the value for other users | You see a protective loop where there is only popularity |
| **A:** Same-side effect **B:** Cross-side effect | A newcomer affects others on the same side (driver to driver) | A newcomer affects the other side (driver to rider) | You miss that one new user can help one group and hurt another |
| **A:** Saturation **B:** Negative effect | One more user adds almost nothing | One more user makes things worse | You treat "no extra benefit" and "actual harm" as the same problem |
| **A:** Local network **B:** Global network | Useful connections mostly stay in one place | Useful connections regularly cross places | You count faraway users as protection in a local fight |
| **A:** Multi-homing **B:** Disintermediation | Users also use a rival platform | A matched pair deals directly, without the platform | You defend against rivals while your own matches walk away |
| **A:** Early lead **B:** Tipping | One platform is currently ahead | The lead is feeding itself and the conditions for winner-take-most hold | You call the contest over while most users have not chosen |
| **A:** Network effect **B:** Moat | Relevant users make the service better | Rivals also face a real barrier to copying that benefit | You assume pricing power that does not exist |

### Interleaved Practice Set

Try each one before opening the answer. In these problems, $c$ is the platform's charge on a trade, and $v$ is what the platform's help on that trade is worth to the pair.

> [!question] Problem 1: The loyal dog walker  
> A dog-walking app has 40,000 walkers across a whole country. A walk costs $20, and the app keeps 20\%. One owner books the same nearby walker 3 times a week for 50 weeks a year. They can easily swap phone numbers. The app's payment and insurance services are worth $1.50 per walk to them.
>
> 1. Do the 40,000 walkers protect the app in this owner's neighbourhood?
> 2. How much could the pair save in a year by going direct?

> [!check]- Answer & Why  
> **1. Mostly no.** The owner needs walkers *nearby*, so this is a local network. Walkers in distant cities add little or nothing for this owner.
>
> **2. $375 a year.**
>
> - Charge per walk: $c = 20\% \times 20 = 4$ dollars
> - Net saving per walk: $c - v = 4 - 1.50 = 2.50$ dollars
> - Walks per year: $3 \times 50 = 150$
> - Yearly saving: $150 \times 2.50 = 375$ dollars
>
> **Why it matters:** The pair repeats, can easily make contact, and has $c > v$. All three point to disintermediation. Adding more walkers would not fix this leak.

> [!question] Problem 2: More drivers, please?  
> In one district, growing from 20 to 60 drivers cuts the average rider wait from 12 minutes to 4. Growing from 60 to 120 cuts it only to 3.5 minutes. Total ride requests stay the same. Most drivers also run a rival app.
>
> Who gains and who loses from drivers 61 to 120? What does this mean for the leader's protection?

> [!check]- Answer & Why
>
> - **Riders** gain very little: a 0.5-minute shorter wait. The cross-side effect is close to **saturation**.
> - **Existing drivers** lose: the same requests are now shared among twice as many drivers. This is a **negative same-side effect**.
> - **Protection is weak.** A rival does not need to match 120 drivers, because about 60 already gives a similar wait. Drivers running both apps also make it easier for the rival to get them.

> [!question] Problem 3: "The race is over"  
> A shopping marketplace holds 70% of today's online buyers in a country. Only 5% of likely buyers have ever shopped online. A new rival charges sellers nothing, and sellers can list on both sites with little effort.
>
> An investor says, "70% share means the market has tipped." Do you agree?

> [!check]- Answer & Why  
> **No, the evidence does not show that.**
>
> - 70% of a small early group says little when 95% of likely buyers have not yet chosen.
> - Free, easy listing gives sellers a low-cost way to join the rival, which helps it beat the cold-start problem.
> - Cheap multi-homing weakens one of the conditions for winner-take-most.
>
> This resembles the eBay and Taobao lesson: a current leader can still lose while the market is young. **Watch:** which site *new* buyers choose, and whether sellers begin listing on the rival.

> [!question] Problem 4: The salon software pitch  
> A company sells appointment software to salons. It says, "We grew from 500 to 5,000 salons, so we have network effects." Each salon uses it only to manage its own calendar.
>
> Is the claim right? What one feature could create a network effect?

> [!check]- Answer & Why  
> **The claim is not supported.** A new salon does not make the software more useful to other salons. This is user growth, not a network effect.
>
> A **customer booking directory** could create a cross-side effect: more salons give customers more choice, and more customers give salons more possible bookings. It would still be mostly local, and it could leak if customers book directly after the first visit. Adding the feature creates a possible benefit, not an automatic moat.

### Novel Transfer Challenge

> [!question] Shared home chargers  
> A startup lets homeowners rent their electric-car chargers to drivers. Its pitch says: "We were first. We have 5,000 chargers across 50 cities, so no one can catch us."
>
> You also learn that:
>
> - Most drivers charge close to home or work, and a few charge on long trips.
> - Hosts can list the same charger on a rival app at almost no cost.
> - A session costs $10, and the platform keeps $2. Its help is worth $0.50 per session to a regular pair.
> - A typical regular driver books the same neighbour 3 times a week for 50 weeks a year.
>
> Grade the pitch. Cover the network effect, reach, leaks and moat, then give one kill condition.

> [!check]- Answer & Why  
> **Network effect: yes, plausibly.** More nearby chargers help drivers, and more nearby drivers help hosts earn (cross-side). More drivers may also compete for the same charging times (negative same-side).
>
> **Reach: mostly local.** An average of 100 chargers per city (5,000 ÷ 50) does not show how many are near a given driver. Long trips add some value to coverage across cities, but most contests can be fought area by area.
>
> **Strength: unknown.** We need to know whether one more nearby charger still improves a driver's chance of finding a free one.
>
> **Leak 1, multi-homing:** Hosts can join a rival cheaply, so the rival can rebuild supply.
>
> **Leak 2, disintermediation:** A regular pair saves $(2 - 0.50) \times 3 \times 50 = 225$ dollars a year by going direct.
>
> **Verdict: a real possible benefit, but a weak moat on this evidence.** Being first helps only if it created something a follower cannot easily get, and the pitch does not show that.
>
> **Kill condition:** A rival recruits enough existing hosts in one city to offer similar charger availability at a lower fee. This hits the multi-homing and local-reach tests. **Signal to watch:** the share of your hosts also listed on the rival, city by city.
>
> **What could change the verdict:** evidence that hosts rarely use rivals and that regular pairs keep booking through the platform, perhaps because its protection becomes worth more than its $2 charge.
