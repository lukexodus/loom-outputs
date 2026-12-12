## Units, rates, and delay arithmetic

### Advance Organizer

**Goal.** By the end of this unit you can answer two questions with a calculator and no guessing:

1. How long does it take to push N bytes onto a wire that runs at R bits per second?
2. How long does it take a signal (the pattern of electricity, light, or radio waves that carries the bits) to cross D meters?

You will also convert units without slips, rearrange one equation to solve for any variable in it, and read percentages such as "1.5% loss" or "40% utilization" as ratios.

**What you already have.** You know a byte is 8 bits and how powers of two work (ch00.it01). You also know basic whole-number arithmetic with small exponents. That is all the arithmetic you need. This unit adds only exponents with minus signs, such as $10^{-3}$, which just means $1/1000$.

**When this procedure applies.** Use it whenever someone gives you a size, a speed, a distance, or a time for data moving between machines and asks you to find one of the others. A "link" in this unit just means one physical connection between two machines: a cable, a fibre, or a radio hop. Later units treat links more carefully.

**Where it comes from.** The unit names are SI prefixes. SI is the International System of Units, the worldwide agreement on how to write multiples like kilo and mega.

> [!question] Entry Prediction  
> Your phone's speed test says **80 Mbps**. You start downloading a file that is **100 MB**. Before calculating anything, guess: is the download about 1 second, 10 seconds, or 100 seconds? Then work out what the naive "100 divided by 80" gives and whether you trust it.

> [!check]- Answer & Why  
> The download takes about **10 seconds**. The naive $100 / 80 = 1.25$ seconds is off by a factor of 8.
>
> The "M" in Mbps counts **megabits**. The "MB" in the file size counts **megabytes**. The file holds $100 \times 10^6 \times 8 = 8 \times 10^8$ bits, and the wire handles $8 \times 10^7$ bits per second. So $8 \times 10^8 / 8 \times 10^7 = 10$ seconds.
>
> Dividing megabytes by megabits per second compares two different currencies. The factor of 8 between bytes and bits is the slip this unit trains out of you.

### Conceptual Why + Worked Example

#### Step zero: read the units

Network speeds are quoted in **bits per second**. File and memory sizes are quoted in **bytes**. Both are real, and both are written with almost identical letters, so the case of the letter carries the meaning.

| Written | Reads as | In bit/s |
| --- | --- | --- |
| 100 Mbit/s, 100 Mb/s, 100 Mbps | 100 megabits per second | $10^8$ |
| 12.5 MB/s | 12.5 megabytes per second | $12.5 \times 8 \times 10^6 = 10^8$ |

The two rows describe the **same speed**. Mbps and MB/s are different units, and one is 8 times the other. Lowercase `b` means bit and uppercase `B` means byte. This is a strong convention, not a law, so check the context when a source is sloppy.

The prefixes are powers of ten, not powers of two:

| Prefix | Symbol | Factor | Prefix | Symbol | Factor |
| --- | --- | --- | --- | --- | --- |
| kilo | k | $10^3$ | milli | m | $10^{-3}$ |
| mega | M | $10^6$ | micro | µ | $10^{-6}$ |
| giga | G | $10^9$ | nano | n | $10^{-9}$ |

Case matters here too. `ms` is milliseconds and `Ms` would be a million seconds. Link speeds always use these exact decimal factors, so 1 Gbit/s is exactly $10^9$ bit/s. You know $2^{10} = 1024$, which is *close to* a thousand, but rates do not use 1024.

#### One equation wearing two costumes

Both questions have the same shape:

$$
\text{amount} = \text{rate} \times \text{time}
$$

- **Pushing bits:** amount is bits, rate is bit/s, and time is how long the sender spends putting the bits onto the wire.
- **Signal crossing:** amount is meters, rate is speed in m/s, and time is how long the front of the signal takes to arrive.

Divide both sides by the rate and you get the form you will use most, $\text{time} = \text{amount} / \text{rate}$. Divide by time instead and you get $\text{rate} = \text{amount} / \text{time}$. This is one relationship, and which variable you solve for is your choice.

#### Worked Example A: pushing a file onto the wire

**Problem.** How long does it take to push a 3 MB file onto a 100 Mbit/s connection?

1. **Write every quantity with its unit.** Size is $3\ \text{MB} = 3 \times 10^6\ \text{byte}$. Rate is $100\ \text{Mbit/s} = 10^8\ \text{bit/s}$. *Why:* a bare "3" or "100" is exactly how the factor-of-8 slip happens.
2. **Convert to one currency.** The rate counts bits, so convert the size: $3 \times 10^6\ \text{byte} \times 8\ \tfrac{\text{bit}}{\text{byte}} = 2.4 \times 10^7\ \text{bit}$. *Why:* the equation only holds when amount and rate count the same thing. Writing the conversion factor as a fraction lets "byte" cancel on paper.
3. **Pick the form that isolates the unknown.** We want time, so $t = S / R$.
4. **Compute and check the units.** $t = \dfrac{2.4 \times 10^7\ \text{bit}}{10^8\ \text{bit/s}} = 0.24\ \text{s}$. The units are bit ÷ (bit/s), and the bits cancel, leaving seconds. A time that does not come out in seconds means a slip.
5. **Cross-check by another route.** $100\ \text{Mbit/s} = 12.5\ \text{MB/s}$, and $3\ \text{MB} / 12.5\ \text{MB/s} = 0.24\ \text{s}$. Two routes to the same answer is a strong sign.

#### Worked Example B: a signal crossing a distance

Signals in glass fibre or copper travel at roughly $2 \times 10^8$ m/s, about two-thirds of the $3 \times 10^8$ m/s that light does in empty space. This is an approximation and varies a little with the cable.

**Problem.** How long for the front of a signal to cross 1,000 km of fibre?

1. **Units first.** $D = 1000\ \text{km} = 10^6\ \text{m}$ and $v = 2 \times 10^8\ \text{m/s}$.
2. **Choose the form.** Time is unknown, so $t = D / v$.
3. **Compute.** $t = \dfrac{10^6\ \text{m}}{2 \times 10^8\ \text{m/s}} = 5 \times 10^{-3}\ \text{s} = 5\ \text{ms}$.

> [!question] Check Before Reading On  
> A provider upgrades the same 1,000 km fibre from 100 Mbit/s to 1 Gbit/s. Does the time for the front of a signal to cross the 1,000 km change? Give a number if you can.

> [!check]- Answer & Why  
> **No.** It stays at 5 ms. The time is $D / v$, and neither distance nor signal speed changed. Speed is set by the physics of the glass.
>
> The upgrade changes how many bits you can **put onto the wire per second**. It does not make any bit travel faster once it is on the wire. This is the second common misconception: a faster link does not mean a faster signal.
>
> Think of a road. A wider entrance lets more cars enter each second, but each car still drives at the same speed once it is on the road.

#### Seeing both clocks on one axis

The picture below uses a single message of 1,500 bytes, which is 12,000 bits. Both bars are drawn to scale on the same time axis.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 200" width="100%" role="img" aria-labelledby="svgt1 svgd1">  
<title id="svgt1">(svg_diagram) To-scale comparison: time to push 12,000 bits at two rates versus time for a signal to cross 1,000 km</title>  
<desc id="svgd1">Three horizontal bars on one time axis from 0 to 5,000 microseconds. Pushing 12,000 bits at 100 Mbit/s takes 120 microseconds, a very short bar. At 1 Gbit/s it takes 12 microseconds, a barely visible bar. The signal crossing 1,000 km takes 5,000 microseconds, a long bar.</desc>  
<g font-family="sans-serif" font-size="13" fill="currentColor" stroke="currentColor">  
<text x="50" y="26" stroke="none">Push 12,000 bits at 100 Mbit/s: 120 µs</text>  
<rect x="50" y="32" width="12" height="18" fill="currentColor" stroke="none" />  
<text x="50" y="76" stroke="none">Push 12,000 bits at 1 Gbit/s: 12 µs</text>  
<rect x="50" y="82" width="1.2" height="18" fill="currentColor" stroke="none" />  
<text x="50" y="126" stroke="none">Signal crosses 1,000 km of fibre: 5,000 µs (5 ms)</text>  
<rect x="50" y="132" width="500" height="18" fill="currentColor" stroke="none" />  
<line x1="50" y1="160" x2="550" y2="160" stroke-width="1.5" />  
<line x1="50" y1="156" x2="50" y2="164" />  
<line x1="300" y1="156" x2="300" y2="164" />  
<line x1="550" y1="156" x2="550" y2="164" />  
<text x="50" y="180" text-anchor="middle" stroke="none">0</text>  
<text x="300" y="180" text-anchor="middle" stroke="none">2,500 µs</text>  
<text x="550" y="180" text-anchor="middle" stroke="none">5,000 µs</text>  
</g>  
</svg>

Tenfold faster rate shrinks the top bars tenfold. The bottom bar does not move. For this small message the signal's crossing time is hundreds of times longer than the time to push the bits, and upgrading the rate cannot touch it.

### Percentages and ratios as rates

A **ratio** compares two quantities by division. A **percentage** is a ratio multiplied by 100, and it always means "percent *of something*". Two ratios matter in networking:

- **Loss** = lost ÷ sent. If 2,000 messages are sent and 30 never arrive, loss is $30 / 2000 = 0.015 = 1.5\%$.
- **Utilization** = rate actually carried ÷ rate the wire can carry. If a 100 Mbit/s connection carries 40 Mbit/s, utilization is $40 / 100 = 40\%$. The connection has $60$ Mbit/s of room left.

Utilization changes your time calculations, because the rate you should plug in is the one you actually get. If only 40 Mbit/s of the 100 is available to you, the 3 MB file from Example A takes $2.4 \times 10^7 / 4 \times 10^7 = 0.6$ s instead of 0.24 s.

### Faded Example

> [!question] Faded Example 1: rate from size and time  
> A camera uploads a 6 MB photo and the upload takes 3 s. What was the rate in Mbit/s?
>
> 1. Size: $6\ \text{MB} = 6 \times 10^6\ \text{byte}$.
> 2. Convert to bits: ______.
> 3. Rearrange $\text{amount} = \text{rate} \times \text{time}$ to isolate rate: $\text{rate} =$ ______.
> 4. Compute in bit/s, then convert to Mbit/s: ______.
> 5. Cross-check by computing in MB/s first and then converting: ______.

> [!check]- Answer & Why  
> 2. $6 \times 10^6 \times 8 = 4.8 \times 10^7$ bit. The rate we want is in bits, so the size must be in bits.  
> 3. $\text{rate} = \text{amount} / \text{time}$. Divide both sides of the one equation by time.  
> 4. $4.8 \times 10^7\ \text{bit} / 3\ \text{s} = 1.6 \times 10^7\ \text{bit/s} = 16\ \text{Mbit/s}$.  
> 5. $6\ \text{MB} / 3\ \text{s} = 2\ \text{MB/s}$, and $2 \times 8 = 16\ \text{Mbit/s}$. ✓
>
> The cross-check agrees, which also confirms the conversion in step 2 was done in the right direction.

> [!question] Faded Example 2: distance from speed and time  
> A signal in fibre travels at $2 \times 10^8$ m/s. How far does the front of the signal get in 2 ms?
>
> 1. Put the time in seconds: ______.
> 2. Choose the form that isolates distance: ______.
> 3. Compute in meters, then convert to km: ______.

> [!check]- Answer & Why
>
> 1. $2\ \text{ms} = 2 \times 10^{-3}\ \text{s}$. Milli means $10^{-3}$, and the speed is per *second*, so the time must be in seconds.
> 2. $D = v \times t$, the same equation as before with distance as the unknown.
> 3. $D = 2 \times 10^8 \times 2 \times 10^{-3} = 4 \times 10^5\ \text{m} = 400\ \text{km}$.
>
> Sanity check: 5 ms covers 1,000 km, so 2 ms should cover $1000 \times 2/5 = 400$ km. ✓

### Boundary Conditions & Failure Modes

The arithmetic is exact. The inputs you feed it often are not.

| Situation | What breaks | What to do |
| --- | --- | --- |
| File sizes quoted as MiB or GiB ($2^{20}$ or $2^{30}$ bytes) | $2^{20} / 10^6 \approx 1.049$ (about 5% more bytes than "MB" suggests). At $2^{30}$ vs $10^9$ the gap is about 7%. | Check which meaning the tool uses. Rates are always decimal. |
| Real transfers carry extra bytes | Delimiters, headers, and escaping (framing from earlier units) add bytes beyond the file's own size. | Treat your result as a **lower bound** on the real time. |
| Utilization below 100% | You do not get the full advertised rate. | Use the rate you actually get, as in the 0.6 s example above. |
| Rate that varies over time | $S / R$ assumes one steady rate. | Read the result as an average. |
| Cable is not a straight line | Distance should be the length of the cable, not the map distance. | Ask for or estimate the real cable length. |
| Mixed prefixes | ms vs s, µs vs ms, M vs m. | Convert everything to bits, bit/s, seconds, meters, and m/s *before* dividing. |
| Percent slips | $0.5\%$ is $0.005$, not $0.5$. Going from 2% to 3% is **one percentage point**, but a 50% *relative* increase. | Say "of what" and which kind of change. |

The two formulas compute two separate pieces of waiting. A real delay can have more pieces than these two. Later units name them and show how they combine, so do not treat your result here as the total.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted problem  
> Your download manager shows **25 MB/s**.
>
> a) Convert this to Mbit/s.  
> b) How long does a 1.5 GB file take at this rate? (Use decimal: $1\ \text{GB} = 1000\ \text{MB}$.)  
> c) The connection is rated 400 Mbit/s. What is the utilization?

> [!check]- Answer & Why  
> a) $25\ \text{MB/s} \times 8 = 200\ \text{Mbit/s}$. Each byte per second is 8 bits per second, so convert by multiplying by 8.
>
> b) $1.5\ \text{GB} = 1500\ \text{MB}$, and $1500 / 25 = 60\ \text{s}$. Staying in MB and MB/s avoids the bit conversion entirely, since both quantities already use the same unit.
>
> c) Utilization is $200 / 400 = 50\%$. Both rates must be in the same unit (here Mbit/s) before dividing. Dividing 25 by 400 would be the byte-vs-bit slip again.

> [!question] Transfer case  
> A company runs a 3,000 km fibre cable and upgrades it from 100 Mbit/s to 1 Gbit/s. It then sends single messages of 1,500 bytes. Using $v = 2 \times 10^8$ m/s:
>
> a) How long does it take to push one message onto the wire, before and after the upgrade?  
> b) How long does the front of the signal take to cross the cable?  
> c) Which of the two times does the upgrade change, and by how much?

> [!check]- Answer & Why  
> a) The message is $1500 \times 8 = 12{,}000$ bits. Before: $12000 / 10^8 = 1.2 \times 10^{-4}\ \text{s} = 120\ \mu\text{s}$. After: $12000 / 10^9 = 12\ \mu\text{s}$.
>
> b) $D = 3 \times 10^6\ \text{m}$, so $t = 3 \times 10^6 / (2 \times 10^8) = 1.5 \times 10^{-2}\ \text{s} = 15\ \text{ms}$.
>
> c) The upgrade changes only the push time, tenfold, saving 108 µs. The crossing time stays 15 ms. 15 ms is $15{,}000\ \mu\text{s}$, about 125 times larger than the old push time of 120 µs, so for messages this small the upgrade barely affects the wait. For a much larger file, the push time would grow and the upgrade would matter far more.

### Retention Anchors

**Decision triggers**

- See a size and a rate? Check *bits or bytes* on both before dividing.
- See a distance and a speed? Check *meters and seconds* before dividing.
- Asked for anything unknown? Write $\text{amount} = \text{rate} \times \text{time}$ and rearrange for it.
- See a percentage? Ask "percent of what?" and write the ratio out first.

**Invariants**

- 1 byte = 8 bits, always. $100\ \text{Mbit/s} = 12.5\ \text{MB/s}$.
- Rates use decimal prefixes: $10^3, 10^6, 10^9$. Signals in fibre or copper move at about $2 \times 10^8$ m/s.
- The rate sets how fast bits are put on the wire. The medium sets how fast the signal travels.
- Units must cancel to the unit you expect. If they don't, you made a slip.

**Common error traps**

- Treating Mbps and MB/s as the same unit (an 8× error).
- Believing a faster link makes the signal travel faster.
- Forgetting milli means $10^{-3}$, so 5 ms is $0.005$ s.
- Reading 0.5% as 0.5.
- Using the advertised rate when the rate you actually get is lower.

The next unit, ch00.it08, looks at describing behavior that unfolds over time. The time arithmetic you just practiced gives you the numbers to attach to it.
