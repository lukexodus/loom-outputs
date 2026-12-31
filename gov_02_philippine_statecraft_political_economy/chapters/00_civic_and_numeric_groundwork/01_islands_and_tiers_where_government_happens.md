## Islands and Tiers: Where Government Happens

### Advance Organizer

A Philippine address is a stack of boxes, each inside a bigger one. For every box, ask one question: **do voters choose officials for this box?**

| Kind of name | What it does | Elects its own officials? |
| --- | --- | --- |
| **Island group** | Says which broad part of the map you are in | No |
| **Administrative region** | Groups places so that national offices can organize their work | No |
| **Local government unit (LGU)**: a defined area with its own officials | Governs local affairs | Yes |
| **National government** | Governs the whole country | Yes (for example, the President) |

One region breaks the second row: the **Bangsamoro Autonomous Region in Muslim Mindanao (BARMM)**. "Autonomous" means it has been given power to run many of its own affairs.

> [!question] Entry Prediction  
> Which of these four have officials chosen by their own voters?  
> (a) Mindanao (b) Ilocos Region (c) Ilocos Norte (d) Batac City

> [!check]- Answer & Why  
> **Only (c) and (d).**
>
> - **Mindanao** is an island group. It is a map label, so there is no "Governor of Mindanao."
> - **Ilocos Region** is an administrative region. National offices use it to organize work, and voters elect no regional head.
> - **Ilocos Norte** is a province, which elects a governor.
> - **Batac City** is a city, which elects a mayor.
>
> A name appearing on a map does not show that anyone is elected to run it.

### Chunked Structure & Dual Coding

#### Chunk 1: Three island groups (map labels)

| Island group | Regions | Example places | A government level? |
| --- | --- | --- | --- |
| **Luzon** (north) | 8 | Batac, Baguio, Manila, Naga in Camarines Sur, Palawan | No |
| **Visayas** (center) | 4 | Cebu, Iloilo, Negros, Leyte | No |
| **Mindanao** (south) | 6 | Davao, Marawi, Cotabato City | No |

An island group is **not the same as one island**. Palawan is a separate island, yet it is counted in the Luzon group.

#### Chunk 2: Local government tiers

A **tier** is a level in a stack. The LGU tiers are **province**, then **city or municipality** (a municipality is a town), then **barangay** (the smallest unit, covering a village or neighborhood).

As of September 2026, official geographic records counted 82 provinces, 149 cities, 1,493 municipalities and 42,010 barangays, arranged in 18 regions. [github](https://github.com/jeffreybernadas/psgc-api/pull/16)

```mermaid
flowchart TD
    N["NATIONAL<br/>elects"]
    N --> P["PROVINCE<br/>elects"]
    P --> M["MUNICIPALITY or<br/>COMPONENT CITY<br/>elects"]
    M --> B1["BARANGAY<br/>elects"]
    N --> I["INDEPENDENT CITY<br/>(HUC or ICC)<br/>elects"]
    I --> B2["BARANGAY<br/>elects"]
```

**How to read it:** an arrow points from a higher level to a unit under it. There are two routes down to a barangay, and one of them **skips the province**.

"Under" does not mean the higher level runs the lower one day to day. The relationship is **supervision**: checking that the lower unit follows the law and stays within its powers. Each elected unit still has its own officials.

#### Chunk 3: Three kinds of city

A city's **charter** is the law that created it and sets its basic rules.

| City kind | How to recognize it | Under the province? | Do its voters vote for governor? | Example |
| --- | --- | --- | --- | --- |
| **Component city** | The ordinary case | Yes | Yes | Batac |
| **Highly urbanized city (HUC)** | At least 200,000 people, plus an income minimum | No | Usually no | Cebu City, Iloilo City, Baguio |
| **Independent component city (ICC)** | Its charter bars residents from voting for provincial officials | No | No | Naga (Camarines Sur) |

The last kind has a confusing name. Despite the word "component," an ICC stands independent of the province. [cityofbalanga](https://cityofbalanga.gov.ph/wp-content/uploads/2019/10/THE-LOCAL-GOVERNMENT-CODE-OF-THE-PHILIPPINES.pdf)

A few HUCs are exceptions on voting. In Lucena and Mandaue, residents kept the right to vote for provincial officials, although the province does not supervise either city. So treat **supervision** and **voting** as two separate questions. [en.wikipedia.com](https://en.wikipedia.com/wiki/Component_City)

#### Chunk 4: Administrative region versus elected government

| Region | What exists at regional level | Elected regional government? |
| --- | --- | --- |
| Most regions (for example Ilocos, Bicol, Western Visayas) | Regional offices of national agencies | No |
| **National Capital Region (Metro Manila)** | A coordinating authority (the MMDA) with an appointed head | No |
| **Cordillera Administrative Region** | Regional offices; voters rejected autonomy in direct yes-or-no votes in 1990 and 1998 | No |
| **BARMM** | The Bangsamoro government, including a Parliament (its elected lawmaking assembly) | **Yes** |

BARMM stands alone among the regions in having an elected government. Voters chose its first regular Parliament on September 14, 2026. [Wikipedia](https://en.wikipedia.org/wiki/Regions_of_the_Philippines)[Wikipedia](https://en.wikipedia.org/wiki/2026_Bangsamoro_Parliament_election)

#### The procedure

1. Name the **barangay**. It elects.
2. Name the **city or municipality**. It elects.
3. If it is a city, identify its **kind**.
4. Add a **province** only if the place is a municipality or component city that belongs to one.
5. Name the **region**. It adds an elected level only if it is BARMM.
6. Add the **national** level. It elects.
7. Leave the **island group** out of the government stack.

#### Worked example 1: a barangay in Batac City, Ilocos Norte

| Step | Finding | Why |
| --- | --- | --- |
| Barangay | Elects | It is the smallest LGU |
| City | Batac City elects | It is an LGU |
| City kind | Component city | It remains part of its province |
| Province | Ilocos Norte elects | Component cities sit under a province, and Batac residents vote for its governor |
| Region | Ilocos Region, no election | It is administrative only |
| National | Elects | It covers the whole country |

**Elected levels: barangay, city, province, national.**

#### Worked example 2: a barangay in Naga City, Camarines Sur

| Step | Finding | Why |
| --- | --- | --- |
| Barangay | Elects | It is an LGU |
| City | Naga City elects | It is an LGU |
| City kind | Independent component city | Its charter keeps residents from voting for provincial officials |
| Province | **Leave it out of the stack** | "Camarines Sur" tells you the location, but that province does not supervise Naga |
| Region | Bicol Region, no election | It is administrative only |
| National | Elects | It directly supervises independent cities |

**Elected levels: barangay, city, national.** The address mentions a province that is not a level above this city.

#### Faded example 1: a barangay in Marawi City, Lanao del Sur

> [!question] Complete the missing steps
>
> - Barangay: elects.
> - City: Marawi City elects. It is a component city.
> - Province: ______
> - Region: ______
> - National: elects.

> [!check]- Answer & Why
>
> - **Province: Lanao del Sur, elected.** A component city sits under its province.
> - **Region: BARMM, elected.** This is the one region that adds an elected level.
>
> **Elected levels: barangay, city, province, Bangsamoro regional, national.** That is one more than the Batac address.

#### Faded example 2: a barangay in Baguio City

> [!question] Complete the stack  
> Baguio is a highly urbanized city, located beside Benguet province in the Cordillera Administrative Region. List every level above the barangay and mark which ones elect.

> [!check]- Answer & Why
>
> - **Baguio City:** elects.
> - **Benguet:** not in the stack, because a highly urbanized city is independent of the province.
> - **Cordillera Administrative Region:** a level of organization with no elected regional government. The word "Administrative" in its name is your clue.
> - **National:** elects.

### Discriminative Contrast

| Confusable pair | First | Second | Deciding test |
| --- | --- | --- | --- |
| Island group / region | **Visayas**: broad map grouping | **Western Visayas**: one administrative region inside it | Is it one of the three broad groups? |
| Region / province | **Ilocos Region**: no elected head | **Ilocos Norte**: elected governor | Is there a governor? |
| Naga / Naga | **Naga, Cebu**: component city, under the province | **Naga, Camarines Sur**: independent component city | Which province, and what city kind? |
| Cordillera / Bangsamoro | **CAR**: administrative | **BARMM**: elected | Do voters elect a regional government? |
| Manila / Metro Manila | **City of Manila**: one city with a mayor | **Metro Manila**: a region of 16 cities and 1 municipality [psa](https://psa.gov.ph/classification/psgc/summary) | One LGU or a group of LGUs? |

**Manila is not the country.** The City of Manila is one city, and Metro Manila is one region out of 18. A problem seen in the capital may look different in Batac, Iloilo or Marawi.

| Tempting claim | Correction |
| --- | --- |
| "Every region has an elected regional government." | Only BARMM does. |
| "Every city is supervised by the surrounding province." | HUCs and ICCs are not. |
| "The mayor of Manila runs Metro Manila." | Each city and the one municipality have their own mayor. |
| "If a place elects its own officials, it must be well governed." | Elections tell you who chooses the officials. They do not show how well those officials perform. |
| "A local problem just means someone is a bad person." | Conduct can matter, but first find which level is responsible and what it is able to do. |

### Exit Check (Retrieval & Discrimination)

> [!question] 1. Build the stack  
> A resident lives in a barangay in Iloilo City, a highly urbanized city in Western Visayas. Name each level above the resident's home and say which elect.

> [!check]- Answer & Why  
> Barangay (elects), Iloilo City (elects), Western Visayas (no elected regional government), national (elects). **No province level**, because a highly urbanized city is independent of the province. Visayas is the island group, so it is not a government level.

> [!question] 2. Build a different stack  
> A resident lives in a barangay in the municipality of Pulilan, Bulacan, in Central Luzon. Which levels elect?

> [!check]- Answer & Why  
> **Barangay, municipality, province and national.** A municipality here sits under its province. Central Luzon is an administrative region, and Luzon is an island group, so neither elects officials.

> [!question] 3. Spot the error  
> A social media post says: "Davao Region voters will choose their regional governor next election." What is wrong?

> [!check]- Answer & Why  
> Davao Region is **administrative**. It has no elected regional governor. The post may have confused the region with one of the provinces inside it, which do elect governors.

> [!question] 4. Separate supervision from voting  
> You learn only that a city is highly urbanized. Can you be certain that (a) the province does not supervise it, and (b) its residents cannot vote for governor?

> [!check]- Answer & Why  
> **(a) Yes. (b) No.** Highly urbanized status makes the city independent of provincial supervision. Residents usually do not vote for governor, but some cities, such as Lucena and Mandaue, are exceptions.

> [!question] 5. An exception to the usual shape  
> Pateros is a municipality in Metro Manila. What sits between it and the national level?

> [!check]- Answer & Why  
> Only the **National Capital Region**, which has no elected regional government. Pateros has **no province**. "Every municipality belongs to a province" is therefore too strong, so check the actual place.

### Retention Anchors

- **Island group = map label.** Luzon, Visayas and Mindanao elect no one.
- **Region = grouping; LGU = elected.**
- **BARMM is the one elected region.**
- **Usual stack:** barangay → municipality or component city → province → national.
- **Independent city stack:** barangay → HUC or ICC → national.
- **Cordillera is administrative; Bangsamoro is autonomous.**
- **Naga (Cebu) is under its province; Naga (Camarines Sur) is not.**
- **Supervision and voting are separate questions.**
- **Manila ≠ Metro Manila ≠ the Philippines.**
