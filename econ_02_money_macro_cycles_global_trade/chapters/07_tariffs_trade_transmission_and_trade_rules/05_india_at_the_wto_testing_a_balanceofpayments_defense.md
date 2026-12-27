## India at the WTO: Testing a Balance-of-Payments Defense

### Advance Organizer

You have seen what tariffs do to prices, producers and trading partners. In the 2018–19 tariff war, steel tariffs drew retaliation against goods such as soybeans. You have also seen Sri Lanka in 2022, where foreign exchange ran short and essential imports could no longer be paid for.

This unit asks a legal question with a macroeconomic core: **when may a country limit imports to protect its balance of payments, and who can make it stop?** By the end you should be able to run three checks on any import restriction:

1. **Rule:** which promise does it touch?
2. **Evidence:** do the reserve figures support the excuse?
3. **Enforcement:** what can a ruling actually make happen?

**Words you need first**

| Term | Plain meaning |
| --- | --- |
| WTO (World Trade Organization) | An organization whose member governments have agreed to a common set of trade rules |
| GATT | The General Agreement on Tariffs and Trade, the WTO's main rulebook for goods |
| Tariff line | One product category in a country's list of import taxes |
| Quantitative restriction | A limit on *how much* may be imported, such as a quota (fixed maximum) or a permit that can be refused |
| IMF (International Monetary Fund) | An international institution that, among other things, monitors countries' reserves and balance of payments |

> [!question] Entry Prediction  
> In 1997, India limits imports across thousands of product categories and says its balance of payments requires this. India imports more goods than it exports. Its foreign-exchange reserves have risen sharply over the previous 20 months.
>
> Which fact will matter most: **(a)** the trade deficit, **(b)** the condition of the reserves, or **(c)** India's status as a developing country? Commit to an answer and a reason.

> [!check]- Answer & Why  
> **(b).** Developing-country status opens the door to a particular exception, but does not satisfy it. The exception then asks about reserves: are they falling seriously, under threat, or too low? A trade deficit alone answers none of these, because money arriving through loans and investment can more than pay for it.

---

### Concrete-to-Abstract Model

#### Two Indian moments

**1991: a real emergency.** India's foreign currency assets fell from US$3.1 billion in August 1990 to US$975 million in July 1991. A country in this position may be unable to pay for essential imports or meet its foreign debts. [website.rbi.org.in](https://website.rbi.org.in/documents/87730/30842423/51018.pdf)

**1997: a different country.** By 21 November, reserves were US$25.1 billion, while the IMF put an adequate level at US$16 billion. Yet India still restricted imports on 2,714 tariff lines, citing its balance of payments. [jusmundi](https://jusmundi.com/en/document/decision/en-india-quantitative-restrictions-on-imports-of-agricultural-textile-and-industrial-products-report-of-the-panel-tuesday-6th-april-1999)[wto](https://www.wto.org/English/Tratop_E/dispu_e/90abr.pdf)

The ledger you learned earlier explains how reserves can rise while goods imports exceed goods exports. Leaving aside changes in the market value of the reserves themselves:

$$
\text{change in reserves} \approx \text{current-account balance} + \text{net financial inflows}
$$

India's current account was in deficit in 1996–97, but financial inflows were larger than that deficit, so reserves grew.

#### Rule family 1: the everyday promises

**Tariff binding.** A member promises a *maximum* tariff, called the **bound rate**, for each tariff line it lists. The rate it actually charges, the **applied rate**, may be lower. Raising a tariff is not automatically illegal.

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 360 225" width="100%" style="max-width:420px" role="img" aria-label="Three tariff bars compared with a 40 percent bound ceiling">  
<title>Bound ceiling and applied tariffs (svg_diagram)</title>  
<text x="180" y="14" text-anchor="middle" font-size="12" fill="currentColor">Bound ceiling vs. applied tariff (svg_diagram)</text>  
<line x1="20" y1="180" x2="340" y2="180" stroke="currentColor" />  
<rect x="40" y="150" width="60" height="30" fill="currentColor" fill-opacity="0.3" stroke="currentColor" />  
<rect x="150" y="105" width="60" height="75" fill="currentColor" fill-opacity="0.3" stroke="currentColor" />  
<rect x="260" y="60" width="60" height="120" fill="currentColor" fill-opacity="0.3" stroke="currentColor" />  
<rect x="260" y="30" width="60" height="30" fill="currentColor" fill-opacity="0.8" stroke="currentColor" />  
<line x1="20" y1="60" x2="340" y2="60" stroke="currentColor" stroke-width="2" stroke-dasharray="6 4" />  
<text x="24" y="53" font-size="12" fill="currentColor">Bound rate: 40%</text>  
<text x="70" y="197" text-anchor="middle" font-size="11" fill="currentColor">Applied 10%</text>  
<text x="180" y="197" text-anchor="middle" font-size="11" fill="currentColor">Raised to 25%</text>  
<text x="290" y="197" text-anchor="middle" font-size="11" fill="currentColor">Raised to 50%</text>  
<text x="180" y="214" text-anchor="middle" font-size="11" fill="currentColor">within promise</text>  
<text x="290" y="214" text-anchor="middle" font-size="11" fill="currentColor">breaks promise</text>  
</svg>

**Most-favored-nation (MFN) rule.** The best tariff treatment given to any country's product must generally be given to the like product from every member. Despite its name, it is a rule of *equal treatment*. There are listed exceptions, such as free-trade agreements.

**Quantity limits.** GATT generally bans quantitative restrictions. India's import limits touched this ban.

#### Rule family 2: the balance-of-payments exception

GATT **Article XVIII, Section B** lets a qualifying developing member restrict imports to:

- prevent or stop a **serious decline** in reserves, or
- raise **inadequate** reserves at a reasonable pace.

The restriction has strings attached:

- It must be **no larger than necessary**.
- It must be **relaxed as conditions improve** and removed when no longer justified.
- A supplementary note says a country need not remove it if removal would soon bring the trouble back.

Developed members have a separate, stricter provision.

The WTO does not have to guess at the reserve figures. GATT Article XV:2 calls for consultation with the IMF and acceptance of its statistical findings on reserves and the balance of payments. [wto](https://www.wto.org/English/Tratop_E/dispu_e/90abr.pdf)

```mermaid
flowchart TD
    A["Import restriction"] --> B{"What does it do?"}
    B -->|"Tariff within bound rate, equal for all"| C["No breach of these two promises"]
    B -->|"Treats members differently"| M["MFN problem"]
    B -->|"Quota, or tariff above bound rate"| D{"Balance-of-payments defense claimed?"}
    D -->|"No"| X["Breach, unless another exception applies"]
    D -->|"Yes"| E{"Reserves seriously falling, threatened, or inadequate?"}
    E -->|"Yes"| F["Allowed only as far as necessary"]
    E -->|"No"| G{"Would removal soon bring that trouble back?"}
    G -->|"Clearly yes"| H["May be kept for now"]
    G -->|"No"| X
```

For tariffs above the bound rate, a 1994 add-on agreement allows certain balance-of-payments charges that work through price, and asks members to prefer these over quotas.

**Invariant:** *the exception tests the reserve position, not whether imports exceed exports.*

#### Rule family 3: dispute settlement and its limits

A complaining government first holds talks with the other side. If these fail, a **panel** (usually three experts) rules. Historically, either side could appeal to the standing **Appellate Body**. The **Dispute Settlement Body**, made up of all members, then adopts the result. Adoption happens unless every member present agrees to block it, so the winner can ensure it goes through.

The appeal step is now broken. The Appellate Body still has no members. A losing party can file an appeal that nobody can hear, which leaves the panel report unadopted. This is called **appealing into the void**. [foreigndiplomacy](https://foreigndiplomacy.org/articles/wto-appellate-body-mpia-bridge-2026.html)

Some members use a stand-in arbitration system, the Multi-Party Interim Appeal Arbitration Arrangement (MPIA). It had 61 parties as of March 2026. India has not joined it. [foreigndiplomacy](https://foreigndiplomacy.org/articles/wto-appellate-body-mpia-bridge-2026.html)[archive.nfprc.org](https://archive.nfprc.org/glossary/wto-dispute-settlement-mechanism/)

```mermaid
flowchart TD
    P["Panel report"] --> Q{"Appealed?"}
    Q -->|"No"| R["Adopted by Dispute Settlement Body"]
    Q -->|"Yes, but no body or agreed substitute"| V["Stuck: not adopted"]
    Q -->|"Yes, under agreed arbitration"| S["Arbitrators decide appeal"]
    R --> T{"Losing member complies by deadline?"}
    S -->|"If breach confirmed"| T
    T -->|"Yes"| U["Member changes its own measure"]
    T -->|"No"| W["Negotiated compensation or authorized retaliation"]
```

**Retaliation** means the winner receives permission to withdraw trade benefits from the loser, for example by raising its own tariffs, up to a level matching the harm. Compensation and retaliation are meant to be temporary substitutes for compliance.

---

### Worked → Faded Practice + Misconception Repair

#### Worked example: *India – Quantitative Restrictions* (case DS90)

The United States brought the complaint. India had reached settlements with several other complaining members.

**Step 1. Classify the measure.**  
These were quantity limits, so the general ban on quantitative restrictions applies.  
*Why first:* the form of a measure determines which promise is at stake.

**Step 2. Identify the defense.**  
India invoked Article XVIII:B.  
*Why:* a restriction that breaks a general rule can still be lawful if an exception's conditions are met.

**Step 3. Fix the date.**  
The panel judged the facts as of its creation on 18 November 1997.  
*Why:* reserves move, so "was it justified?" needs a "when?". [wto](https://www.wto.org/english/res_e/publications_e/ai17_e/gatt1994_art18_jur.pdf)

**Step 4. Test the level.**

$$
\frac{25.1}{16} \approx 1.57
$$

Reserves were about 57% above the IMF's adequate level.  
*Why:* this tests the "inadequate reserves" condition.

**Step 5. Test the direction.**  
Reserves were US$17 billion in March 1996 and US$22.4 billion in March 1997, then US$25.1 billion in November. [wto](https://www.wto.org/english/res_e/publications_e/ai17_e/gatt1994_art18_jur.pdf)

$$
\frac{25.1-17.0}{17.0}\times 100 \approx 47.6\%
$$

*Why:* a comfortable level could still be in serious trouble if it were collapsing. This one had been rising, and the panel found neither a serious decline nor a threat of one.

**Step 6. Test removal.**  
India argued that lifting the limits at once would endanger its reserves. The IMF's view was that macroeconomic policy instruments alone could manage the external position, meaning tools such as interest rates, the exchange rate and the government budget.  
*Why:* to keep a restriction under the supplementary note, a return of trouble must be clearly likely and follow fairly soon. A distant possibility is not enough. [wto](https://www.wto.org/English/Tratop_E/dispu_e/90abr.pdf)

**Step 7. Reach the finding.**  
The restrictions were not justified. The Appellate Body, then functioning, agreed.

**Step 8. Trace enforcement.**  
The reports were adopted on 22 September 1999. India and the United States then negotiated deadlines: April 2000 for most items and April 2001 for up to 715 others. India later reported that it had removed the last restrictions effective 1 April 2001.  
*Why it matters:* the ruling created an obligation, and India's government carried out the change. Winning did not remove the limits overnight. [italaw18127569%20 %20India%20 %20Quantitative%20Restrictions%20 %20Status%20Report%2C%20July%2014%2C%202000%20%28English%29 +2](https://www.italaw.com/sites/default/files/case-documents/trade/DS90/italaw18127569%20-%20India%20-%20Quantitative%20Restrictions%20-%20Status%20Report%2C%20July%2014%2C%202000%20%28English%29.pdf)

**Where the evidence was arguable.** "Adequate" depends on the yardstick. The panel report also records a stricter measure, based on short-term foreign obligations, under which more than US$27 billion would have been needed. The panel gave great weight to the IMF's assessment while also examining other evidence. A good analysis states which yardstick it uses and why. [jusmundi](https://jusmundi.com/en/document/decision/en-india-quantitative-restrictions-on-imports-of-agricultural-textile-and-industrial-products-report-of-the-panel-tuesday-6th-april-1999)

#### Your turn: the December dip

> [!question] Faded Example  
> After the panel was created, Asia was in a currency crisis, and India's reserves dipped to US$23.9 billion in December 1997.  
> [wto](https://www.wto.org/english/res_e/publications_e/ai17_e/gatt1994_art18_jur.pdf)
>
> - **Step 1 (done):** the change was $23.9-25.1=-1.2$ billion.
> - **Step 2:** calculate the percent change.
> - **Step 3:** compare the new level with US$16 billion, treating that benchmark as roughly still valid.
> - **Step 4:** does the dip by itself revive India's defense? Why?

> [!check]- Answer & Why  
> **Step 2:** $(-1.2/25.1)\times 100 \approx -4.8\%$.
>
> **Step 3:** $23.9/16 \approx 1.49$, so reserves remained about 49% above the benchmark.
>
> **Step 4:** No. A decline is not automatically a *serious* decline. Its seriousness depends on its size and on the cushion that remains. Reserves also reached US$26.2 billion in April 1998 and stood at US$24.1 billion at the end of June. A sustained, steep fall toward the benchmark would have called for a different analysis. [wto](https://www.wto.org/english/res_e/publications_e/ai17_e/gatt1994_art18_jur.pdf)

#### Misconception repair

**"A trade deficit automatically gives a country the right to restrict imports."**  
It does not. India imported more goods than it exported *while its reserves were rising*, and it lost. A deficit means the country must finance the gap or draw down assets. It is not by itself an economic loss: buyers receive goods, and foreigners may willingly lend or invest. A deficit can contribute to reserve trouble, but the trouble has to be shown. Even then, other conditions still apply.

**"The WTO can repeal a country's tariff."**  
It cannot rewrite national law or instruct customs officers. In DS90, the Appellate Body's output was a recommendation that the Dispute Settlement Body ask India to bring its measures into conformity with its obligations. That is a real legal obligation backed by possible retaliation, but the member itself must change the measure. [wto](https://www.wto.org/English/Tratop_E/dispu_e/90abr.pdf)

**The void in practice.** In a later dispute, a panel examined India's duties of 10% and 20% on goods such as mobile phones and base stations, where India's bound rate was 0%. It ruled against India on central claims. India appealed the reports in the Japanese and European Union cases in 2023, to a body that could not hear them. [WT/DS588/R/Add.1 17 April 2023 (23-2702) Page: 1/129 Original: English +2](https://www.wto.org/english/tratop_e/dispu_e/588r_a_e.pdf)

This was a tariff-binding case, not a replay of the balance-of-payments defense. It shows that *finding a breach* and *being able to enforce the finding* are separate questions.

---

### Exit Check (Production & Transfer)

> [!question] Part 1: Explain the cause  
> In four or five sentences, explain how India could have a goods trade deficit and still fail the balance-of-payments test.

> [!check]- Answer & Why  
> A goods trade deficit is only one part of the balance of payments. Other current-account receipts and financial inflows can cover it. In India's case, financial inflows exceeded the current-account deficit, so reserves rose. The legal exception asks whether reserves are seriously declining, threatened or inadequate, or whether removing the limits would soon produce those conditions. The evidence did not show this.
>
> A strong answer connects **financing → reserve position → legal condition**. Saying only "the IMF disagreed with India" leaves out the causal link.

> [!question] Part 2: A new case  
> Country K is a hypothetical developing WTO member outside the stand-in appeal arrangement. It runs a trade deficit.
>
> **Year 0:** reserves have fallen from $30 billion to $14 billion in 12 months, and are still falling. The IMF puts adequacy at $22 billion. K does two things:
>
> - raises its bicycle tariff from 10% to 30% for all members (bound rate: 35%);
> - places quotas on a broad range of consumer imports.
>
> **Year 2:** reserves are $36 billion and rising, adequacy is $24 billion, and the quotas remain. No evidence suggests that removing them would soon cause trouble. A member brings a case, the panel rules against K, and K appeals.
>
> Assess (a) the bicycle tariff, (b) the quotas at Year 0, (c) the quotas at Year 2, and (d) what the ruling can enforce.

> [!check]- Answer & Why  
> **(a)** The tariff is within the bound rate and applied equally. It breaks neither promise, so K needs no balance-of-payments defense for it. It can still raise costs for buyers.
>
> **(b)** The quotas touch the ban on quantity limits, but the defense is strong. Reserves fell $(14-30)/30 \approx -53\%$ and are only $14/22 \approx 64\%$ of the adequate level. K must still show the quotas go no further than necessary, explain why price-based measures would not do, and follow WTO consultation requirements.
>
> **(c)** The original reason has gone. Reserves are $36/24 = 1.5$ times the adequate level and rising. With no sign that trouble would soon return, K should remove the quotas. A measure that was justified when introduced can become unjustified later.
>
> **(d)** With no functioning Appellate Body and no agreed substitute, K's appeal leaves the report unadopted. The complainant cannot obtain WTO-authorized retaliation on the strength of it. It can negotiate, or seek K's agreement to arbitrate the appeal. K's legal obligations still exist, but the route to enforcing this finding is blocked.

---

### Retention Anchors

**Core primitives**

- **Binding:** a tariff ceiling, which may sit above the rate actually charged.
- **MFN:** equal tariff treatment across members, with listed exceptions.
- **Balance-of-payments exception:** a conditional, temporary permission tied to reserves.
- **Ruling:** an obligation on a member, not a direct repeal of its law.

**Causal edges**

- Current-account deficit **+** larger financial inflows → reserves can rise.
- Serious reserve decline, threat or inadequacy → a restriction may be justified.
- Conditions improve → restrictions must be relaxed or removed.
- Adopted finding **+** noncompliance → compensation may be negotiated, or retaliation authorized.
- Appeal with no body to hear it → report stays unadopted.

**Boundary conditions**

- A tariff within its binding can still be economically costly.
- A trade deficit does not prove a balance-of-payments emergency.
- Reserve adequacy depends on the date and the yardstick.
- Developing-country status gives access to the XVIII:B test, not an automatic pass.
- A blocked appeal stops adoption of that report. It does not abolish WTO rules or block every dispute.

**Three-question recall:** *Which promise? What do the reserves show? What can be enforced?*
