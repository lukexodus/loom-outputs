## Scientific Notation, Exponent Rules, and SI Prefixes

### Advance Organizer

**Goal.** By the end of this unit you can:

- write any very large or very small number in a compact form;
- multiply and divide such numbers by hand;
- replace a prefix like "nano" with its power of ten;
- say how many powers of ten separate two sizes, for example an atom and its nucleus.

**Why a chemistry course starts here.** Atoms are absurdly small and atom counts are absurdly large. An atom is about 0.0000000001 m across. Chemists count atoms in numbers like 602,000,000,000,000,000,000,000. Writing, reading, and multiplying those strings of zeros by hand invites mistakes. The tools in this unit remove the zeros without changing the value.

**Prerequisites (one-line refreshers).**

- *Basic arithmetic:* you can add, subtract, multiply, and divide whole numbers, fractions, and decimals, using a calculator when you want one.
- *Technical English and answers with units:* every measured answer carries its unit word (such as "m" for metres) written next to the number. In this unit the unit is just a label riding along. How units behave inside calculations is the next unit's job.

**When this procedure applies.** Use it whenever a number has a long run of zeros, whenever a length or amount is written with a prefix (nm, pm, µm, mm, km), and whenever you need to know "about how big is this compared with that?"

**New terms, defined as we go:**

- A **power of ten** is 10 multiplied by itself some number of times.
- The small raised number is the **exponent**. In $10^3$ the exponent is 3, and it counts how many tens are multiplied together.
- A **coefficient** is the ordinary number in front of the power of ten.

---

> [!question] Entry Prediction  
> Try these without a calculator, using only your sense of size.
>
> 1. Is $10^{-3}$ a negative number? Which is bigger, $10^{-3}$ or $10^{-6}$?
> 2. A student adds $2 \times 10^{3} + 3 \times 10^{5}$ by "adding the exponents" and gets $5 \times 10^{8}$. Does that answer look plausible?

> [!check]- Answer & Why
>
> 1. $10^{-3}$ is **not** negative. It equals 0.001, a small positive number. The minus sign in the exponent says "go the small direction" and says nothing about the sign of the number. $10^{-3}$ (0.001) is bigger than $10^{-6}$ (0.000001), because a thousandth is larger than a millionth.
> 2. It is not plausible. $2 \times 10^{3}$ is 2000 and $3 \times 10^{5}$ is 300,000, so the sum must be a little over 300,000. $5 \times 10^{8}$ is 500,000,000, off by a factor of more than a thousand. Exponents combine by adding only when numbers are *multiplied*. Why, and what to do for sums, comes below.

---

### Conceptual Why + Worked Example

#### Idea 1: A power of ten counts tens

Start with the concrete. $10^3$ means three tens multiplied: $10 \times 10 \times 10 = 1000$. The exponent equals the number of zeros after the 1.

Now extend downward. Each step down the ladder divides by 10:

| Written | Value | What the exponent does |
| --- | --- | --- |
| $10^{3}$ | 1000 | three tens multiplied |
| $10^{2}$ | 100 | two tens multiplied |
| $10^{1}$ | 10 | one ten |
| $10^{0}$ | 1 | step down again: $10 \div 10$ |
| $10^{-1}$ | 0.1 | step down again: $1 \div 10$ |
| $10^{-2}$ | 0.01 | $0.1 \div 10$ |
| $10^{-3}$ | 0.001 | $0.01 \div 10$, which is $1 \div 1000$ |

This ladder explains $10^0 = 1$ and refutes the first misconception. A negative exponent means "divide by that many tens," so the number gets small. It stays positive. $10^{-3}$ is the same as $\dfrac{1}{10^3} = 0.001$.

#### Idea 2: Scientific notation

**Scientific notation** writes a number as

$$
a \times 10^{n}, \qquad 1 \le a < 10,
$$

where $a$ is the coefficient and $n$ is a whole-number exponent (positive, negative, or zero). The rule "$a$ is at least 1 and less than 10" makes the form unique, so two people writing the same number get the same answer.

**Worked Example A: large number to scientific notation.**  
Write 602,000,000,000,000,000,000,000.

1. *Find where the decimal point is.* A whole number has its decimal point at the far right, after the last zero.
2. *Move the point so exactly one nonzero digit stands to its left.* That gives 6.02, which satisfies $1 \le a < 10$. The point passes 23 digits on the way (602 followed by 21 zeros is 24 digits, and we stop after the first).
3. *Record the number of moves as the exponent.* We moved left, which made the coefficient smaller, so the power of ten must restore the size: the exponent is positive.

Result: $6.02 \times 10^{23}$.

**Worked Example B: small number to scientific notation.**  
Write 0.00000072.

1. The decimal point sits before the first 0.
2. Move it right until one nonzero digit is on its left: 7.2. It moves 7 places (past six zeros and the 7).
3. Moving right made the coefficient bigger, so the power of ten must shrink it back: the exponent is negative.

Result: $7.2 \times 10^{-7}$.

**Direction rule, with the reason.** Moving the point left gives a positive exponent and moving it right gives a negative exponent. The power of ten always undoes what the coefficient change did.

---

#### Idea 3: Exponent rules for multiplying and dividing

**Why exponents add when multiplying.** Write the tens out:

$$
10^{2} \times 10^{3} = (10 \times 10) \times (10 \times 10 \times 10) = 10^{5}.
$$

Five tens in total, and $2 + 3 = 5$. In general, $10^{m} \times 10^{n} = 10^{m+n}$.

**Why exponents subtract when dividing.**

$$
\frac{10^{5}}{10^{2}} = \frac{10 \times 10 \times 10 \times 10 \times 10}{10 \times 10} = 10 \times 10 \times 10 = 10^{3}.
$$

Two of the tens in the top pair off with the two tens in the bottom, leaving $5 - 2 = 3$ tens. In general, $\dfrac{10^{m}}{10^{n}} = 10^{m-n}$.

The same rules hold when an exponent is negative. Adding $-24$ means stepping 24 places down the ladder.

**Worked Example C: the target calculation.**  
Compute $(6.02 \times 10^{23}) \times (1.67 \times 10^{-24})$. Treat both as plain numbers for now.

1. *Multiply the coefficients on their own:* $6.02 \times 1.67 = 10.0534$. This is the ordinary-arithmetic step.
2. *Combine the powers of ten by adding exponents:* $10^{23} \times 10^{-24} = 10^{23 + (-24)} = 10^{-1}$.
3. *Put the pieces together:* $10.0534 \times 10^{-1}$.
4. *Repair the coefficient.* 10.0534 is not between 1 and 10. Rewrite it as $1.00534 \times 10^{1}$. Then $1.00534 \times 10^{1} \times 10^{-1} = 1.00534 \times 10^{0}$. Since $10^{0} = 1$, this is about **1.01**.
5. *Sanity check by size.* Roughly, $6 \times 10^{23}$ times $1.7 \times 10^{-24}$ is about $10 \times 10^{-1} = 1$. ✓

Keep this answer in mind. These two numbers come back later in the course, and their product turns out to be remarkably tidy.

**Division works the same way (divide coefficients, subtract exponents).** For example, $\dfrac{8.0 \times 10^{6}}{2.0 \times 10^{2}} = 4.0 \times 10^{6-2} = 4.0 \times 10^{4}$.

---

#### Idea 4: SI prefixes

**SI** is the International System of Units, the standard set of metric units that scientists everywhere share. A **prefix** is a syllable placed in front of a unit that stands for a power of ten. Replacing the prefix with its power of ten is all that "converting" means in this unit.

| Prefix | Symbol | Power of ten | Everyday-scale example |
| --- | --- | --- | --- |
| pico | p | $10^{-12}$ | a typical chemical bond is on the order of 100 pm |
| nano | n | $10^{-9}$ | visible light has wavelengths of roughly 400 to 700 nm |
| micro | µ | $10^{-6}$ | a bacterium is about 1 to 2 µm |
| milli | m | $10^{-3}$ | a thickness of a few mm |
| centi | c | $10^{-2}$ | the width of a fingernail is about 1 cm |
| *(none)* |  | $10^{0}$ | a metre, m |
| kilo | k | $10^{3}$ | a short walk is about 1 km |

(Bigger prefixes such as mega and giga exist but are outside this unit.)

**Worked Example D: change the prefix by shifting exponents.**  
Express 3.2 nm in metres, then in pm.

1. *Swap the prefix for its power of ten:* 3.2 nm $= 3.2 \times 10^{-9}$ m.
2. *To reach pm, rewrite $10^{-9}$ using $10^{-12}$.* Since $3 + (-12) = -9$, we have $10^{-9} = 10^{3} \times 10^{-12}$.
3. *Substitute:* $3.2 \times 10^{3} \times 10^{-12}$ m $= 3200 \times 10^{-12}$ m $= 3200$ pm.

Smaller prefix means a bigger count. The same physical length takes 1000 times as many picometres as nanometres. ✓

---

#### Idea 5: Orders of magnitude, and a picture of the scale

The **order of magnitude** of a quantity is its power of ten, and the number of **orders of magnitude** between two sizes is the difference of their exponents. Dividing the sizes subtracts the exponents.

(svg_diagram)  
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 170" role="img" aria-label="Powers of ten ruler from 10 to the minus 15 metres up to 10 cubed metres, marking nucleus, atom, and SI prefixes" font-family="sans-serif" font-size="12" fill="currentColor">

<title>(svg_diagram) Powers of ten ruler from 10^-15 m to 10^3 m with prefixes; nucleus and atom marked five steps apart</title>  
<line x1="20" y1="100" x2="700" y2="100" stroke="currentColor" stroke-width="2" />  
<path d="M30 96V104 M66 96V104 M102 96V104 M138 96V104 M174 96V104 M210 96V104 M246 96V104 M282 96V104 M318 96V104 M354 96V104 M390 96V104 M426 96V104 M462 96V104 M498 96V104 M534 96V104 M570 96V104 M606 96V104 M642 96V104 M678 96V104" stroke="currentColor" stroke-width="1" />  
<path d="M30 90V110 M138 90V110 M246 90V110 M354 90V110 M462 90V110 M570 90V110 M678 90V110" stroke="currentColor" stroke-width="2" />  
<g text-anchor="middle">  
<text x="30" y="126">10⁻¹⁵</text>  
<text x="138" y="126">10⁻¹²</text>  
<text x="246" y="126">10⁻⁹</text>  
<text x="354" y="126">10⁻⁶</text>  
<text x="462" y="126">10⁻³</text>  
<text x="570" y="126">10⁰</text>  
<text x="678" y="126">10³</text>  
<text x="138" y="146">pico (p)</text>  
<text x="246" y="146">nano (n)</text>  
<text x="354" y="146">micro (µ)</text>  
<text x="462" y="146">milli (m)</text>  
<text x="570" y="146">1 m</text>  
<text x="678" y="146">kilo (k)</text>  
</g>  
<circle cx="30" cy="100" r="4" fill="currentColor" />  
<circle cx="210" cy="100" r="4" fill="currentColor" />  
<line x1="30" y1="54" x2="30" y2="96" stroke="currentColor" stroke-dasharray="3 3" />  
<line x1="210" y1="54" x2="210" y2="96" stroke="currentColor" stroke-dasharray="3 3" />  
<path d="M30 76H210" stroke="currentColor" stroke-width="1.5" />  
<text x="36" y="46">nucleus, ~10⁻¹⁵ m</text>  
<text x="210" y="46" text-anchor="middle">atom, ~10⁻¹⁰ m</text>  
<text x="120" y="70" text-anchor="middle">5 orders of magnitude</text>  
<text x="372" y="22" text-anchor="middle">each tick is one power of ten; each step right is ×10</text>  
</svg>

**Worked Example E: atom versus nucleus.**  
An atom is about $10^{-10}$ m across and its nucleus about $10^{-15}$ m.

1. *Divide the larger size by the smaller:* $\dfrac{10^{-10}}{10^{-15}} = 10^{-10 - (-15)} = 10^{5}$.
2. *Read the result:* the atom is about $10^{5}$ (one hundred thousand) times wider than its nucleus, so the two sizes are **five orders of magnitude** apart.
3. *Make it concrete.* If the nucleus were a 1 cm marble, the atom would be $10^{5}$ cm wide. Since centi means $10^{-2}$ m, that is $10^{5} \times 10^{-2}$ m $= 10^{3}$ m, about **1 km**. Picture a marble at the centre of a one-kilometre-wide sphere. Almost all of an atom's width is empty of nucleus.

**Boundary on this model.** Order-of-magnitude reasoning gives *scale*, not precision. Real atoms range from about 0.1 to 0.5 nm across and real nuclei vary with the element. "Five orders" is a trustworthy rough answer, not a measurement.

---

### Faded Example

**Faded 1 (most steps shown).** Compute $\dfrac{2.4 \times 10^{5}}{6.0 \times 10^{-3}}$.

> [!question] Fill in the blanks
>
> 1. Divide the coefficients: $2.4 \div 6.0 = $ ____.
> 2. Subtract the exponents: $5 - (-3) = $ ____.
> 3. Combine: ____ \times 10^{\text{____}}.
> 4. Is the coefficient between 1 and 10? If not, rewrite it and adjust the exponent. Final answer: ____.
> 5. Check the size: does your answer match roughly $240{,}000 \div 0.006$?

> [!check]- Answer & Why
>
> 1. $2.4 \div 6.0 = 0.4$.
> 2. $5 - (-3) = 8$. Subtracting a negative exponent moves you *up* the ladder, the opposite of the dividing step in the "why" section.
> 3. $0.4 \times 10^{8}$.
> 4. 0.4 is less than 1, so rewrite it as $4.0 \times 10^{-1}$. Then $4.0 \times 10^{-1} \times 10^{8} = 4.0 \times 10^{7}$. **Final: $4.0 \times 10^{7}$.**
> 5. $240{,}000 \div 0.006 = 40{,}000{,}000 = 4.0 \times 10^{7}$ ✓. The check works because dividing by a tiny number (0.006) makes the result much bigger than the starting number, and $10^{7}$ is bigger than $10^{5}$.
>
> The common slip is forgetting step 4. After you divide or multiply coefficients, look at the result and ask whether it is still between 1 and 10.

**Faded 2 (fewer steps shown).** A bond length is 45 pm. Write it in metres in scientific notation, then in nm.

> [!question] Complete it
>
> 1. Replace the prefix: 45 pm = 45 \times 10^{\text{____}} m.
> 2. Fix the coefficient so it is between 1 and 10: ____.
> 3. Rewrite the power so it uses nano, $10^{-9}$, and state the length in nm: ____.

> [!check]- Answer & Why
>
> 1. Pico is $10^{-12}$, so 45 pm $= 45 \times 10^{-12}$ m.
> 2. $45 = 4.5 \times 10^{1}$, so $4.5 \times 10^{1} \times 10^{-12} = 4.5 \times 10^{-11}$ m.
> 3. Split $10^{-11} = 10^{-2} \times 10^{-9}$ (check: $-2 + (-9) = -11$). So the length is $4.5 \times 10^{-2}$ nm $= 0.045$ nm.
>
> Sanity check: a picometre is much smaller than a nanometre, so the nm number should be *smaller* than the pm number. 0.045 is smaller than 45 ✓. Fewer big units are needed to cover the same length.

---

### Boundary Conditions & Failure Modes

**1. Adding or subtracting does not add exponents (refuting misconception 2).**  
The "add the exponents" rule comes from multiplication, where tens pile up. When you add two numbers, you are combining *amounts*, and you can only combine amounts measured in the same-sized chunks. First rewrite both numbers with the **same power of ten**, then add the coefficients and keep that power.

*Example:* $2.0 \times 10^{3} + 3.0 \times 10^{5}$.

- Rewrite $2.0 \times 10^{3}$ as $0.020 \times 10^{5}$. This is the same number, since $0.020 \times 100 = 2.0$ and $10^{5} \div 100 = 10^{3}$.
- Add the coefficients: $0.020 + 3.0 = 3.020$.
- Result: $3.02 \times 10^{5}$.
- Check: $2000 + 300{,}000 = 302{,}000$ ✓.

**2. A negative exponent does not make the number negative (refuting misconception 1).**  
$10^{-3} = 0.001$. A number is negative only if there is a minus sign in front of the whole number, as in $-3 \times 10^{-3}$. Do not confuse the two minus signs.

**3. The coefficient drifts out of range.**  
After multiplying, a result such as $10.05 \times 10^{-1}$ or $0.4 \times 10^{8}$ is a correct value but not scientific notation. Rewrite it with $1 \le a < 10$ and adjust the exponent so the value does not change.

**4. Order of magnitude is not precision.**  
$9 \times 10^{3}$ and $1 \times 10^{4}$ have different exponents but are close in size. $1 \times 10^{4}$ and $9 \times 10^{4}$ share an exponent but differ by a factor of nine. Use order of magnitude for "about how big, compared with what?" and never to report a measured value.

**5. Symbols and keys.**

- "m" by itself is metres, while "mm" is millimetres, so read symbols as a pair: prefix letter then unit letter.
- µ (micro) is not m (milli). They differ by a factor of 1000.
- On a calculator, enter $a \times 10^{n}$ using the exponent key (often labelled EXP, EE, or $\times 10^{x}$), not by typing a separate "× 10" and a power. Key layouts vary, so check your calculator's guide. If a result looks wildly off in size, recheck the exponent sign first.

---

### Exit Check (Unassisted Problem & Transfer)

> [!question] Unassisted Problem  
> Do all four by hand, then check with your calculator.  
> a) Write 0.00000382 in scientific notation.  
> b) Compute $4.5 \times 10^{3} + 2.0 \times 10^{4}$.  
> c) Compute $(2.0 \times 10^{-3}) \times (3.5 \times 10^{-5})$.  
> d) Express 250 pm in nm.

> [!check]- Answer & Why  
> a) Move the point right 6 places to get 3.82, so $3.82 \times 10^{-6}$. Moving right means a negative exponent.  
> b) Match powers first: $4.5 \times 10^{3} = 0.45 \times 10^{4}$. Add: $0.45 + 2.0 = 2.45$, so $2.45 \times 10^{4}$. Check: $4500 + 20{,}000 = 24{,}500$ ✓. Adding the exponents here would be the misconception.  
> c) Coefficients: $2.0 \times 3.5 = 7.0$. Exponents: $-3 + (-5) = -8$. Result: $7.0 \times 10^{-8}$. The coefficient is already in range.  
> d) $250 \text{ pm} = 250 \times 10^{-12}$ m $= 2.5 \times 10^{2} \times 10^{-12}$ m $= 2.5 \times 10^{-10}$ m. Split $10^{-10} = 10^{-1} \times 10^{-9}$ to get $2.5 \times 10^{-1}$ nm $= 0.25$ nm. The nm number is smaller than the pm number, as expected for a bigger prefix.

> [!question] Transfer (novel case)  
> A virus particle is about 100 nm wide. A hydrogen atom is about $1 \times 10^{-10}$ m wide. (i) Write the virus width in metres in scientific notation. (ii) How many orders of magnitude separate the two sizes? (iii) Roughly how many hydrogen atoms would fit side by side across the virus?

> [!check]- Answer & Why  
> (i) $100 \text{ nm} = 1 \times 10^{2} \times 10^{-9}$ m $= 1 \times 10^{-7}$ m.  
> (ii) Divide the larger size by the smaller: $\dfrac{10^{-7}}{10^{-10}} = 10^{-7 - (-10)} = 10^{3}$. That is **three** orders of magnitude.  
> (iii) The ratio is $10^{3}$, so about **1000** atoms fit across the virus. Because this uses only exponent subtraction, no zeros need counting. The answer is a scale estimate and should be read as "on the order of a thousand," not exactly 1000.

---

### Retention Anchors

**Decision triggers**

- **Long string of zeros?** Move the decimal point until one nonzero digit is on its left. Left means positive exponent, right means negative.
- **Multiplying powers of ten?** Add the exponents. **Dividing?** Subtract them.
- **Adding or subtracting?** Match the powers of ten first, then work only with the coefficients.
- **Prefix in the problem?** Replace it with its power of ten: p $10^{-12}$, n $10^{-9}$, µ $10^{-6}$, m $10^{-3}$, c $10^{-2}$, k $10^{3}$.
- **"How much bigger?"** Divide the sizes and subtract the exponents. The result is the number of orders of magnitude.

**Invariants (always true)**

- Rewriting a number in a different form never changes its value.
- $10^{0} = 1$, and every step down the ladder divides by 10.
- After any multiply or divide, check that the coefficient is at least 1 and less than 10.
- The final size check is cheap: estimate with round numbers, and the exponent of your answer should match.

**Common error traps**

| Trap | Why it fails | Fix |
| --- | --- | --- |
| "$10^{-3}$ is negative" | the minus belongs to the *direction* on the ladder | $10^{-3} = 0.001 > 0$ |
| "Add the exponents in a sum" | exponents add only in *products* | match powers, add coefficients |
| Leaving coefficient as 0.4 or 10.05 | breaks the $1 \le a < 10$ form | rewrite, adjust exponent |
| Confusing m and µ, or nm and pm | factors of 1000 | read prefix symbol, look up its power |
| Treating "five orders" as exact | order of magnitude is scale, not precision | use it to judge size, not to report data |

**Next unit.** The next unit (ch00.it02) shows how to carry the *units* themselves through a calculation so you can check an answer's meaning as well as its size.
