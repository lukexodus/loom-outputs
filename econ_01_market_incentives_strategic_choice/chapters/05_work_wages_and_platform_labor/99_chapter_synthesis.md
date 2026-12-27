## Chapter 5 Synthesis: Work, Wages, and Platform Labor

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    A["Marginal product of the next worker"] --> C["Marginal revenue product"]
    B["Money kept per unit sold"] --> C
    C --> D["Labor demand: how many workers are worth hiring"]

    E["Whether to work"] --> G["Labor supply: total hours offered"]
    F["How long to work: substitution vs income effect"] --> G
    H["Job risk and unpleasantness"] --> G

    D --> I["Wage and employment"]
    G --> I
    J["Shifts: newcomers, automation, output demand"] --> D
    J --> G
    H --> K["Compensating differential"]
    K --> I

    L{"Does the employer have wage power?"} -->|"No"| I
    L -->|"Yes"| M["Hiring cost above wage, so wage below MRP"]
    M --> I
    N["Minimum wage: how high is the floor?"] --> L
    N --> O["Adjustment dials: jobs, hours, benefits, pace, prices"]

    P["What the pay rule counts"] --> Q["Effort on counted tasks"]
    Q --> R["Quality, safety and other uncounted tasks"]

    I --> S["Platform pay and costs"]
    S --> T["Free entry or capped entry"]
    T --> U["Trips per rider and net hourly earnings"]
    U --> E
```

**The chapter in one line:** find who is deciding, what changes for their *next* choice, and who else can respond.

### Side-by-Side Discrimination Table

| Confusable pair | Use the first when... | Use the second when... | Failure mode |
| --- | --- | --- | --- |
| **Marginal product vs marginal revenue product** | You are counting extra *output* | You are valuing that output in money | Comparing units of output directly with a wage |
| **Wage vs marginal cost of hiring** | The employer can hire more without noticeably raising pay | Attracting one more means raising pay for others too | Applying "MRP at least the wage" to a monopsony and overstating hiring |
| **Movement along a curve vs shift** | Only the wage changes | Quantity changes at every wage (newcomers, risk, technology) | Saying a higher wage "shifts supply" |
| **Whether to work vs how many hours** | Someone is deciding to join at all | Someone already working is choosing shift length | Assuming surge pay makes every current rider work longer |
| **Substitution vs income effect** | Time off now costs more, pushing hours up | Feeling better off raises the wish for free time, pushing hours down | Treating one force as if it always wins |
| **Compensating differential vs monopsony gap** | Pay differs because the *job* is more or less attractive | Pay is below MRP because the *employer* has wage power | Calling every low or high wage exploitation or generosity |
| **Competitive floor vs monopsony floor** | Many employers compete | One or a few employers set wages | Predicting job effects without checking market power and floor height |
| **Hourly pay vs piece rate** | Output is hard to count or quality matters greatly | Output is measurable and quality can be protected | Rewarding the count and losing what was not counted |
| **Short run vs long run on a platform** | The number of riders has not yet changed | Riders have had time to join or leave | Treating a temporary pay gain as permanent |

### Interleaved Practice Set

> [!question] 1. The only packing shed  
> A packing shed is the only employer in a remote village. It sells each basket for ₱20, and its output does not affect that price. Everyone hired gets the same daily wage.
>
| Workers | Daily wage needed | Total baskets per day |
| --- | --- | --- |
| 1 | ₱300 | 40 |
| 2 | ₱350 | 75 |
| 3 | ₱400 | 103 |
| 4 | ₱450 | 127 |
| 5 | ₱500 | 142 |
>
> (a) How many workers does the shed hire, and at what wage? (b) What happens with a ₱450 minimum wage? (c) With a ₱600 minimum wage?

> [!check]- Answer & Why
>
| Worker | MRP | Extra cost with no minimum |
| --- | --- | --- |
| 1st | ₱800 | ₱300 |
| 2nd | ₱700 | ₱400 |
| 3rd | ₱560 | ₱500 |
| 4th | ₱480 | ₱600 |
| 5th | ₱300 | ₱700 |
>
> **(a)** It hires **3 workers at ₱400**. The 4th brings in ₱480 but adds ₱600 to the wage bill, because the first three also get a raise.
>
> **(b)** It hires **4 workers at ₱450**. Each of the first four now costs exactly ₱450 extra, and the 4th is worth ₱480. The floor raises both pay and jobs.
>
> **(c)** It hires **2 workers at ₱600**. The 3rd is worth only ₱560. Five people want the job, so three who are willing go without it.
>
> **Why:** the same policy tool can raise or cut employment, depending on the floor's height.

> [!question] 2. The generous new trip rate  
> A delivery app has 600 orders per hour and 200 riders. Riders get ₱60 per trip, spend ₱10 per trip, and have ₱30 of other costs per online hour. Their next-best work also nets ₱120 per hour. The app raises trip pay to ₱70. Orders stay at 600, riders are similar, and anyone can join.
>
> (a) Find net hourly pay before and just after the raise. (b) How many riders are online in the long run? (c) Will each existing rider work longer in the short run?

> [!check]- Answer & Why  
> **(a)** Before: (60 − 10) × 600/200 − 30 = **₱120**. Just after: (70 − 10) × 600/200 − 30 = **₱150**.
>
> **(b)** Entry continues until net pay returns to ₱120: 60 × 600/N − 30 = 120, so **N = 240**. Trips per rider fall from 3 to 2.5.
>
> **(c)** **It cannot be determined.** The substitution effect pushes toward longer shifts and the income effect toward shorter ones. Newcomers joining tells you about *whether* to work, not *how long* each current rider works.
>
> **Who gains:** customers likely wait less because more riders are idle. Riders' early gain fades as entry dilutes it.

> [!question] 3. Safer, but more automated  
> Many fish processors compete for workers. They install guards that make cutting work much safer. They also buy machines that take over some cutting tasks. Buyers barely purchase more fish when it gets slightly cheaper. What happens to the wage and employment? Does a lower wage show that processors gained wage power?

> [!check]- Answer & Why
>
> - **Safety:** more people are willing to do the job, so supply shifts right. This lowers the wage and raises employment.
> - **Automation:** task loss is large compared with the small rise in output sales, so demand likely shifts left. This lowers both.
>
> **The wage falls.** **Employment is uncertain**, because the two shifts push it in opposite directions.
>
> A lower wage does **not** by itself show monopsony. Part of the drop is a smaller compensating differential, and part is lower demand. Workers can still be better off from less risk, but the combined effect on them is not settled by the wage alone.

> [!question] 4. More boxes, better business?  
> A bakery switches a packer from ₱100 per hour to ₱3 per box. Hourly output rises from 30 boxes (1 damaged) to 40 boxes (8 damaged). Each intact box brings in ₱10. Each damaged box costs the bakery ₱15. Did the change help? Suggest one fix.

> [!check]- Answer & Why
>
|  | Hourly pay | Piece rate |
| --- | --- | --- |
| Value of intact boxes | 29 × 10 = ₱290 | 32 × 10 = ₱320 |
| Damage cost | ₱15 | ₱120 |
| Pay | ₱100 | ₱120 |
| Left for the bakery, before other costs | **₱175** | **₱80** |
>
> The count rose, but the bakery did worse. The pay rule rewarded boxes, not intact boxes.
>
> **Fix:** pay only for **intact** boxes, so the packer bears some cost of rushing. Then test it, because inspection costs money and care may still not return to its old level.

### Novel Transfer Challenge

> [!question] The guaranteed hour  
> An online image-labeling service has 12,000 tasks per hour and pays ₱10 per task. There are 1,200 similar labelers logged in, each able to finish up to 20 tasks per hour. Their next-best work pays ₱100 per hour, and they have no extra costs.
>
> A new rule requires at least **₱150 per logged-in hour**, with the service paying any shortfall. The number of tasks and the price per task stay the same.
>
> 1. What would the service pay in top-ups if all 1,200 stayed logged in?
> 2. How could it avoid top-ups without cutting the number of tasks done?
> 3. Who wins and who loses?
> 4. If it pays top-ups instead, what new work incentive problem appears?
> 5. A commentator says, "Minimum wages can raise employment, so this one will bring more labelers into paid work." Evaluate the claim.

> [!check]- Answer & Why  
> **1.** Each labeler gets 10 tasks, or ₱100, so the shortfall is ₱50. The total is **₱60,000 per hour**. More people would also want to log in, which would enlarge the shortfall.
>
> **2.** It can **cap logins at 800**. Each then gets 15 tasks and earns ₱150. This is within the 20-task limit, and the task bill stays at ₱120,000.
>
> **3.** The **800 insiders** gain ₱50 per hour. The **400 removed** lose access, though they can still earn ₱100 elsewhere, so their loss in this simple model is small. Real workers differ, and someone with poor outside options would lose more. Others who now want to join are also shut out.
>
> **4.** For anyone receiving a top-up, finishing one more task no longer raises total pay until earnings pass ₱150. The guarantee acts like **hourly pay**, so effort may fall. The service might respond with speed targets or removals, which could in turn reduce accuracy.
>
> **5.** The claim does not follow. Job gains from a minimum wage rely on an employer with wage power, where a floor lowers the *extra cost* of hiring one more. Here the pool of tasks is fixed and labelers can freely join at first. Nothing in the scenario creates more paid work. A cap is the likely response if the service is allowed to use one.
>
> **Carry forward:** ask who can still show up, what each person is now rewarded for, and which dial the firm can turn.
