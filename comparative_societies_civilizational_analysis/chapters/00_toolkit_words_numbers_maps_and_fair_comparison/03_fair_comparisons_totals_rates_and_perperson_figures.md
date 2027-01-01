## Fair Comparisons: Totals, Rates, and Per-Person Figures

### Advance Organizer

**Goal.** You will turn raw totals into figures you can compare, work backwards to a missing total, and say what an average leaves out.

**Refresher.** You need only division, and rearranging an equation such as $a = b \div c$ into $b = a \times c$.

**When to use this.** Use it whenever two places of **different size** are compared, whether by money, crimes, doctors or survey answers. Diagnosing an unfamiliar country starts here, because a misread number distorts every later judgment about its people and its government.

**Start with two cases.** In 2025, India's economy produced several times as much as Norway's. India also had far more people to share it among. Both facts matter, and they answer different questions.

> [!question] Entry Prediction  
> India's total yearly output in 2025 was about **7 times** Norway's. India had about 1,464 million people and Norway about 5.6 million.
>
> Which country produced more **per person**, and by roughly how much: India by 7 times, about equal, or Norway by more than 30 times? Commit to an answer before opening the key.

> [!check]- Answer & Why  
> **Norway, by about 35 times.** India's total is about 7 times larger, but it is shared among about 261 times as many people. Dividing 261 by 7.4 gives about 35.
>
> The tempting mistake is to read "bigger total" as "richer people." A total tells you the size of the whole. It says nothing about the size of each share until you divide.

```plaintext
(Keep your prediction in mind. The next section shows the steps.)
```

### Conceptual Why + Worked Example

#### Why divide?

Household A earns $600 a week and has 6 members. Household B earns $400 and has 2. A has more money in total, but B has $200 per member against A's $100. Division puts both households on the same footing: **one person**.

#### Three tools

**1. Rate per 100 or per 1,000.** A rate says how many cases there are for every 100 or 1,000 people.

$$
\text{rate per } k = \frac{\text{number of cases}}{\text{number of people}} \times k
$$

Here $k$ is the group size you choose, such as 100 or 1,000. Suppose Town X reports 300 thefts among 100,000 people, and Town Y reports 80 among 10,000.

- Town X: $300 \div 100{,}000 \times 1{,}000 = 3$ thefts per 1,000 people.
- Town Y: $80 \div 10{,}000 \times 1{,}000 = 8$ thefts per 1,000 people.

X has more thefts, but Y has more theft **for its size**. A rate per 100 is the same thing as a percentage.

**2. GDP (gross domestic product).** This is the value of all the finished goods and services produced inside a country's borders in one year. "Finished" prevents double counting: the bread is counted, and the flour inside it is not counted again. GDP is a **total**. You can also read it, roughly, as the income that production creates.

**3. Per-capita figure.** "Per capita" means "for each person."

$$
\text{GDP per capita} = \frac{\text{GDP}}{\text{population}} \qquad\text{so}\qquad \text{GDP} = \text{GDP per capita} \times \text{population}
$$

The second form recovers a missing total.

```mermaid
flowchart TD
    A["Total: a count or money amount"] --> C["Divide by number of people"]
    B["Population"] --> C
    C --> D["Per-person figure"]
    D -->|"multiply by 100 or 1,000"| E["Rate per 100 or 1,000"]
    D -->|"multiply by population"| A
    D --> F{"What does it hide?"}
    F --> G["Who receives it?"]
    F --> H["Where does it come from?"]
```

#### Worked example: two oil and gas sellers

Norway and Nigeria both sell large amounts of oil and gas. Here are World Bank figures for 2025, converted to US dollars.

- GDP was 530,756 million dollars for Norway and 290,794 million for Nigeria. [datacatalogfiles.worldbank.org](https://datacatalogfiles.worldbank.org/ddh-published/0038130/DR0046441/GDP.pdf)
- Population was about 5.6 million in Norway and 237.5 million in Nigeria. [api.agentdatahub.de](https://api.agentdatahub.de/tables/wb.SP.POP.TOTL/WORLD)

**Step 1. Check that the figures match.** Both use the same year, currency and publisher. *Why:* otherwise the gap might come from the measuring rather than the countries.

**Step 2. Line up the units.** GDP is in millions of dollars, so write population in millions of people: 5.611 and 237.528. *Why:* the "millions" then cancel, leaving dollars per person.

**Step 3. Divide.**

$$
\text{Norway: } \frac{530{,}756}{5.611} \approx \$94{,}600 \qquad \text{Nigeria: } \frac{290{,}794}{237.528} \approx \$1{,}224
$$

**Step 4. Compare all three ratios.**

| Comparison | Ratio |
| --- | --- |
| Total GDP, Norway to Nigeria | about 1.8 times |
| Population, Nigeria to Norway | about 42 times |
| GDP per capita, Norway to Nigeria | about 77 times |

*Why:* $1.8 \times 42 \approx 77$. A modest gap in totals becomes a huge gap per person because the sharing groups differ so much.

**Step 5. Ask where the income comes from.**

- In Norway, oil and gas is the largest sector by value produced, government revenue and export value. It made up 57% of the value of goods exported in 2025. Exports are things sold to other countries. [norskpetroleum](https://www.norskpetroleum.no/en/economy/governments-revenues)[norskpetroleum](https://www.norskpetroleum.no/en/production-and-exports/exports-of-oil-and-gas/)
- In Nigeria, the oil sector was only about 3% of output late in 2025. Yet oil, gas and other mineral products were about 88% of export earnings in July to September 2025. [allafrica](https://allafrica.com/stories/202606100516.html)[thepinnacleng](https://thepinnacleng.com/economy/nigerias-crude-oil-export-revenue-hits-%E2%82%A612-81trn-in-q3-maintains-dominance)

*Why:* both Nigerian figures are rates per 100, but they divide by **different things**. One divides by everything produced, the other by everything sold abroad. Always ask, "Percent of what?"

**Step 6. Ask who receives it.** Norway has formal rules that send much of the petroleum money to the state, through taxes and direct ownership stakes. The GDP per capita figure does not show this. It also does not show who ends up with Nigeria's oil money, so that needs separate evidence. [norskpetroleum](https://www.norskpetroleum.no/en/economy/governments-revenues)

An invented case shows how much an average can hide. Two villages each have 10 people and $1,000 of income.

| Village | Who gets what | Average | A person in the middle of the line gets |
| --- | --- | --- | --- |
| Even | 10 people get $100 each | $100 | $100 |
| Uneven | 1 person gets $910, 9 get $10 each | $100 | $10 |

The averages match, but daily life does not.

### Faded Example

Now compare India with Germany, using 2025 figures.

| Country | GDP (million US$) | Population (millions) |
| --- | --- | --- |
| India | 3,908,963 | 1,463.866 |
| Germany | 5,118,496 | 83.522 |

Sources for the table: World Bank GDP and population. [datacatalogfiles.worldbank.org](https://datacatalogfiles.worldbank.org/ddh-published/0038130/DR0046441/GDP.pdf)[api.agentdatahub.de](https://api.agentdatahub.de/tables/wb.SP.POP.TOTL/WORLD)

> [!question] Fill the missing steps
>
> 1. Units: both columns are in millions, so dividing gives dollars per person. *(Done for you.)*
> 2. India's GDP per capita = ______
> 3. Germany's GDP per capita = ______
> 4. Germany's total is ______ times India's. India's population is ______ times Germany's. Germany's per-person figure is ______ times India's.
> 5. China's GDP per capita was about $13,862 and its population about 1.41 billion. Its total GDP was about ______.

> [!check]- Answer & Why  
> 2. $3{,}908{,}963 \div 1{,}463.866 \approx \$2{,}670$  
> 3. $5{,}118{,}496 \div 83.522 \approx \$61{,}283$  
> 4. About **1.3** times, **17.5** times and **23** times. Check: $1.3 \times 17.5 \approx 23$.  
> 5. $\$13{,}862 \times 1.41 \text{ billion} \approx \$19.5 \text{ trillion}$. You multiply because per capita is each person's equal share, and adding up all the shares rebuilds the total. This agrees with the World Bank's figures for China. [data.worldbank.org](https://data.worldbank.org/?locations=US-CN)

The same division can reverse a ranking, as this picture shows for India and Norway.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 520 215" width="100%" role="img">  
<title>(svg_diagram) India leads on total GDP, Norway leads on GDP per person, 2025</title>  
<g fill="currentColor" font-family="sans-serif" font-size="13">  
<text x="10" y="20" font-weight="bold">Total GDP, 2025 (svg_diagram)</text>  
<text x="10" y="48">India</text>  
<text x="10" y="76">Norway</text>  
<text x="388" y="48">USD 3.91 trillion</text>  
<text x="129" y="76">USD 0.53 trillion</text>  
<text x="10" y="128" font-weight="bold">GDP per person, 2025</text>  
<text x="10" y="156">India</text>  
<text x="10" y="184">Norway</text>  
<text x="97" y="156">USD 2,670</text>  
<text x="388" y="184">USD 94,594</text>  
</g>  
<rect x="80" y="35" width="300" height="18" fill="`#d97706`" />  
<rect x="80" y="63" width="41" height="18" fill="`#2563eb`" />  
<rect x="80" y="143" width="8.5" height="18" fill="`#d97706`" />  
<rect x="80" y="171" width="300" height="18" fill="`#2563eb`" />  
</svg>

### Boundary Conditions & Failure Modes

#### Does GDP per capita show how well people get along?

No. A large international survey asked whether "most people can be trusted." The share saying yes is itself a rate per 100.

| Country | GDP per capita, 2025 | Say yes, per 100 (surveys 2017–2018) |
| --- | --- | --- |
| Norway | $94,594 | 72 |
| United States | $90,027 | 37 |
| Germany | $61,283 | 45 |
| China | $13,862 | 64 |
| Indonesia | $5,060 | 5 |
| Nigeria | $1,224 | 13 |

Money figures are from the World Bank for Germany, Nigeria and Norway, the United States and China, and Indonesia. Trust figures are from a King's College London report on the World Values Survey. [data.worldbank.org +3](https://data.worldbank.org/indicator/NY.GDP.PCAP.CD)

China's GDP per capita was less than one sixth of the American figure, yet far more people there answered yes. The years do not match, so treat this as a broad contrast rather than a precise measurement.

The trust number has limits too. In the same report, only 13 per 100 in China said they trust people they meet for the first time, against 68 in Norway. [Inference] People may picture different groups when they hear "most people," so one question cannot capture how a society holds together. [kcl](https://www.kcl.ac.uk/policy-institute/assets/the-state-of-social-trust.pdf)

Trust is also not fixed forever. In the United States it fell from 50% in 1990 to 35% in 1995. [kcl](https://www.kcl.ac.uk/policy-institute/assets/the-state-of-social-trust.pdf)

#### Other ways the procedure misleads

| Problem | What goes wrong | What to do |
| --- | --- | --- |
| Prices differ between countries | A dollar buys more in some places | Look for price-adjusted figures, often labelled "PPP" |
| Some income goes to foreign owners | Production inside the border is not all local income | Ask who owns the producers |
| Very small populations | A few cases swing the rate sharply | Check the raw count and several years |
| Method changes | A total can jump although daily life did not | Check whether statisticians revised their method |
| Prices rise over time | Money totals grow without more goods | Compare figures adjusted for price changes |

Price adjustment matters a great deal here. On that basis, the World Bank puts 2025 GDP per capita at about 104,000 for Norway and 9,500 for Nigeria. The gap shrinks from 77 times to about 11 times. It remains large, but the size of your conclusion depends on the measure. [data.worldbank.org](https://data.worldbank.org/indicator/NY.GDP.PCAP.PP.CD)

One more caution: the arithmetic compares results. It does not show that copying Norway's oil rules into Nigeria's institutions would produce Norway's figures. Existing institutions, informal norms and enforcement all affect what a new formal rule does.

### Exit Check (Unassisted Problem & Transfer)

> [!question] Problem 1: two invented countries
>
|  | Veld | Marr |
| --- | --- | --- |
| GDP | $84 billion | $45 billion |
| Population | 12 million | 3 million |
| Survey: "most people can be trusted" | 360 of 1,500 | 150 of 1,500 |
>
> In Marr, a single foreign-owned copper mine accounts for 70% of GDP. In Veld, production is spread across many farms and workshops.
>
> a) Find each country's GDP per capita and trust rate per 100.  
> b) How much of Marr's GDP comes from outside the mine, in total and per person?  
> c) An analyst says, "Marr's typical person is richer and its society is more united." Judge this claim.

> [!check]- Answer & Why  
> a) Veld: $84{,}000 \div 12 = \$7{,}000$ per person, and $360 \div 1{,}500 \times 100 = 24$ per 100. Marr: $45{,}000 \div 3 = \$15{,}000$, and $150 \div 1{,}500 \times 100 = 10$ per 100. (GDP is written here in millions.)
>
> b) The other 30% is $0.30 \times 45 = \$13.5$ billion, or $4,500 per person. This counts production outside the mine. It does not count whatever mine money stays in Marr through wages or taxes.
>
> c) Neither half is supported. A higher average does not show what a typical person gets, especially when one foreign-owned mine produces most of the output. The survey also points the other way on trust, although one question cannot settle how united a society is. Next, you would ask who receives the mine income and what the government collects from it.

> [!question] Problem 2: a new situation  
> A minister of an invented country says, "Our GDP doubled from $100 billion to $200 billion, so every citizen is twice as well off." Over the same period, population grew from 30 million to 50 million. Both GDP figures are already adjusted for price changes.
>
> a) How much did GDP per capita change?  
> b) A health report gives 1.8 doctors per 1,000 people for the later year. How many doctors is that?  
> c) What would you still need to know before judging whether citizens are better off?

> [!check]- Answer & Why  
> a) It rose from about $3,333 to $4,000, an increase of **20%**, not 100%. Most of the growth in the total was shared among additional people.
>
> b) Rearrange the rate: $1.8 \times 50{,}000{,}000 \div 1{,}000 = 90{,}000$ doctors.
>
> c) You need to know who received the added income and where it came from. You would also want to know whether the doctors can be reached by most people. A national rate is an average, so one city could have many doctors while villages have few.

### Retention Anchors

**Decision triggers**

- Places of different size → divide before comparing.
- Missing total → multiply the per-person figure by population.
- Missing case count → multiply the rate by population, then divide by 100 or 1,000.
- A percentage → ask, "Percent of what?"

**Invariants**

- GDP is a total. GDP per capita is an equal-share average.
- $\text{total ratio} \times \text{inverse population ratio} = \text{per-capita ratio}$. For Norway and Nigeria: $1.8 \times 42 \approx 77$.
- Match year, currency and units before comparing.

**Error traps**

- "Bigger total, richer people."
- "GDP per capita is what a typical person earns."
- "Richer means more trusting."
- Stopping at the average without asking **who receives it** and **where it comes from**.

**Sources:**

- [World Bank: GDP 2025](https://datacatalogfiles.worldbank.org/ddh-published/0038130/DR0046441/GDP.pdf)
- [World Bank population 2025, via AgentDataHub](https://api.agentdatahub.de/tables/wb.SP.POP.TOTL/WORLD)
- [World Bank: GDP per capita](https://data.worldbank.org/indicator/NY.GDP.PCAP.CD)
- [World Bank: United States and China](https://data.worldbank.org/?locations=US-CN)
- [World Bank GDP per capita table, filed copy](https://downloads.regulations.gov/FDA-2025-N-6075-0008/content.pdf)
- [World Bank: price-adjusted GDP per capita](https://data.worldbank.org/indicator/NY.GDP.PCAP.PP.CD)
- [Norwegian Petroleum: government revenues](https://www.norskpetroleum.no/en/economy/governments-revenues)
- [Norwegian Petroleum: oil and gas exports](https://www.norskpetroleum.no/en/production-and-exports/exports-of-oil-and-gas/)
- [AllAfrica: Nigeria's oil share of output](https://allafrica.com/stories/202606100516.html)
- [The Pinnacle: Nigeria's Q3 2025 exports](https://thepinnacleng.com/economy/nigerias-crude-oil-export-revenue-hits-%E2%82%A612-81trn-in-q3-maintains-dominance)
- [King's College London: The state of social trust](https://www.kcl.ac.uk/policy-institute/assets/the-state-of-social-trust.pdf)
