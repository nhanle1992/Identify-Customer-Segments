Here is an original, non-plagiarized rewrite that keeps the meaning and structure but changes the wording and phrasing.

***

# Data Dictionary for Customer Segmentation

## Introduction

This project relies on two primary demographic datasets:

- `Udacity_AZDIAS_Subset.csv` – Demographic information for a sample of the **German general population**, containing 891,211 individuals and 85 attributes. [1][2]
- `Udacity_CUSTOMERS_Subset.csv` – Demographic information for **customers of a German mail-order company**, with 191,652 individuals and the same 85 attributes. [2][3]

Both tables share an identical set of columns, so each feature is defined consistently across the general population and customer records. This document explains every variable in the order in which it appears in the files and groups features by their measurement level (e.g., person, household, building, or region). Information such as feature type, scale, and encodings for missing or unknown values is summarized separately in the file `AZDIAS_Feature_Summary.csv`. [1][3][4]

### Table of Contents

1. Person-level attributes  
2. Household-level attributes  
3. Building-level attributes  
4. RR4 micro-cell attributes  
5. RR3 micro-cell attributes  
6. Postcode-level attributes  
7. RR1 regional attributes  
8. PLZ8 macro-cell attributes  
9. Community-level attributes  

***

## 1. Person-level attributes

### 1.1 AGER_TYP  
Category describing “best-ager” profile.  
- -1: value not available  
- 0: no assignment possible  
- 1: passive older adults  
- 2: culturally oriented older adults  
- 3: experience-seeking older adults  

### 1.2 ALTERSKATEGORIE_GROB  
Approximate age group derived from first-name analysis.  
- -1: missing  
- 0: cannot be estimated  
- 1: younger than 30  
- 2: 30–45  
- 3: 46–60  
- 4: older than 60  
- 9: synthetic, uniformly distributed age  

### 1.3 ANREDE_KZ  
Gender indicator.  
- -1: missing  
- 0: undetermined  
- 1: male  
- 2: female  

### 1.4 CJT_GESAMTTYP  
Customer-journey profile indicating preferred information and purchasing channels.  
- 0: unknown  
- 1: low-interest consumers in advertising and consumption  
- 2: traditional consumers with low advertising and consumption interest  
- 3: store-focused, advertising-interested shoppers  
- 4: online-focused, advertising-interested shoppers  
- 5: highly enthusiastic, cross-channel consumers  
- 6: advertising enthusiasts with limited cross-channel behavior  

### 1.5 FINANZ_MINIMALIST … FINANZ_HAUSBAUER  
Financial attitude scales across several dimensions. Each coded value applies to all listed variables.  
- -1: missing  
- 1: very high expression of the trait  
- 2: high  
- 3: average  
- 4: low  
- 5: very low  

Dimension meaning:  
- MINIMALIST – low engagement with financial products  
- SPARER – saver-oriented  
- VORSORGER – precaution-focused  
- ANLEGER – investor-oriented  
- UNAUFFAELLIGER – inconspicuous financial behavior  
- HAUSBAUER – oriented toward home ownership  

### 1.6 FINANZTYP  
Dominant financial profile for the person.  
- -1: missing  
- 1: low financial interest (MINIMALIST)  
- 2: saver (SPARER)  
- 3: home-ownership oriented (HAUSBAUER)  
- 4: precautionary (VORSORGER)  
- 5: investor (ANLEGER)  
- 6: inconspicuous (UNAUFFAELLIGER)  

### 1.7 GEBURTSJAHR  
Reported year of birth; a value of 0 denotes missing data.  

### 1.8 GFK_URLAUBERTYP  
Vacation-style segment.  
- 1: event-focused travelers  
- 2: family vacationers  
- 3: winter sports travelers  
- 4: culture-oriented tourists  
- 5: nature enthusiasts  
- 6: hikers  
- 7: older “golden-ager” travelers  
- 8: locally rooted vacationers  
- 9: package-tour travelers  
- 10: connoisseurs  
- 11: active families  
- 12: does not take vacations  

### 1.9 GREEN_AVANTGARDE  
Indicates whether the person belonged to an environmentally engaged youth segment.  
- 0: not part of the green avant-garde  
- 1: member of the green avant-garde  

### 1.10 HEALTH_TYP  
Health orientation profile.  
- -1: missing  
- 0: cannot be classified  
- 1: critically reserved  
- 2: health- and hygiene-oriented  
- 3: carefree hedonists  

### 1.11 LP_LEBENSPHASE_FEIN  
Detailed life-stage classification, combining age and income/household situation.  
(Values 1–40 describe specific combinations such as young low-income singles, wealthy retired homeowners, multi-person households with top earners, etc.; the original numeric mapping is retained as in the source.)  

### 1.12 LP_LEBENSPHASE_GROB  
Aggregated life-stage groups.  
- 1: young, single low- or middle-income earners  
- 2: older, single low- or middle-income earners  
- 3: single high-income earners  
- 4: couple households with low or average income  
- 5: high-income couples  
- 6: single parents  
- 7: low- or middle-income families  
- 8: high-income families  
- 9: younger multi-person households with average income  
- 10: older multi-person households with low or average income  
- 11: younger high-income multi-person households  
- 12: older high-income multi-person households  

### 1.13 LP_FAMILIE_FEIN  
Fine-grained family-type indicator.  
- 0: unknown  
- 1: single  
- 2: couple without children  
- 3: young single parent  
- 4: single parent with teenager  
- 5: single parent with adult child  
- 6: young family  
- 7: family with teenager  
- 8: family with adult child  
- 9: shared living arrangement  
- 10: two-generation household  
- 11: multi-generation household  

### 1.14 LP_FAMILIE_GROB  
Coarse family-type category.  
- 0: unknown  
- 1: single (maps to fine-scale 1)  
- 2: couple (fine-scale 2)  
- 3: single-parent households (fine-scale 3–5)  
- 4: family with children (fine-scale 6–8)  
- 5: multi-person, non-nuclear households (fine-scale 9–11)  

### 1.15 LP_STATUS_FEIN  
Detailed socio-economic status.  
- 1: typical low-income households  
- 2: low-income, seeking orientation  
- 3: upwardly mobile low-income households  
- 4: rural residents  
- 5: minimalistic but high-income households  
- 6: self-employed or independent workers  
- 7: highly educated “title-holder” households  
- 8: new homeowners  
- 9: established homeowners  
- 10: very high earners  

### 1.16 LP_STATUS_GROB  
Broad socio-economic status.  
- 1: low-income (fine 1–2)  
- 2: average income (fine 3–5)  
- 3: independent/self-employed (fine 6–7)  
- 4: homeowners (fine 8–9)  
- 5: top earners (fine 10)  

### 1.17 NATIONALITAET_KZ  
Name-based nationality indicator.  
- -1: missing  
- 0: undetermined  
- 1: German-sounding names  
- 2: foreign-sounding names  
- 3: assimilated names  

### 1.18 PRAEGENDE_JUGENDJAHRE  
Dominant socio-cultural context in a person’s youth (avant-garde vs. mainstream, East vs. West).  
Codes 1–15 map to specific historical periods and movements, such as war years, economic miracle, peace movement, ecological movements, or digital media generation, differentiated by East/West where relevant.  

### 1.19 RETOURTYP_BK_S  
Return behavior type for mail-order purchases.  
- 0: unknown  
- 1: highly influenceable “crazy shoppers”  
- 2: demanding heavy returners  
- 3: incentive-driven normal returners  
- 4: conservative low returners  
- 5: determined minimal returners  

### 1.20 SEMIO_* variables  
Personality dimensions across multiple semantic scales (SOZ, FAM, REL, MAT, VERT, LUST, ERL, KULT, RAT, KRIT, DOM, KAEM, PFLICHT, TRADV).  
- -1 or 9: missing / unknown  
- 1: strongest affinity  
- 2: very strong affinity  
- 3: strong affinity  
- 4: average affinity  
- 5: low affinity  
- 6: very low affinity  
- 7: minimal affinity  

Abbreviations:  
- SOZ – socially minded  
- FAM – family oriented  
- REL – religious  
- MAT – materialistic  
- VERT – dreamy  
- LUST – pleasure seeking  
- ERL – event oriented  
- KULT – culture oriented  
- RAT – rational  
- KRIT – critical  
- DOM – dominant  
- KAEM – combative  
- PFLICHT – dutiful  
- TRADV – tradition oriented  

### 1.21 SHOPPER_TYP  
Shopping behavior profile.  
- -1: missing  
- 0: externally supplied hedonists  
- 1: stressed shoppers  
- 2: family shoppers  
- 3: demanding shoppers  

### 1.22 SOHO_KZ  
Indicator for small office/home office usage.  
- -1: missing  
- 0: no SOHO  
- 1: SOHO present  

### 1.23 TITEL_KZ  
Academic title flag.  
- -1: missing  
- 0: no information  
- 1: Dr.  
- 2: Dr. Dr.  
- 3: Prof.  
- 4: Prof. Dr.  
- 5: other title  

### 1.24 VERS_TYP  
Insurance behavior type.  
- -1: missing  
- 1: focused on social security  
- 2: individualistic and more risk-tolerant  

### 1.25 ZABEOTYP  
Energy-consumption style.  
- -1 or 9: missing  
- 1: environmentally friendly (“green”)  
- 2: “smart” users  
- 3: adequately supplied  
- 4: price-sensitive  
- 5: seeking guidance  
- 6: indifferent  

***

## 2. Household-level attributes

### 2.1 ALTER_HH  
Age band of the household head, encoded as ranges of birth years; 0 indicates that no dominant age could be established.  

### 2.2 ANZ_PERSONEN  
Count of adults in the household.  

### 2.3 ANZ_TITEL  
Number of people in the household holding an academic or professional title.  

### 2.4 HH_EINKOMMEN_SCORE  
Approximate household net income bracket.  
- -1 or 0: unknown  
- 1: very high income  
- 2: high income  
- 3: above-average income  
- 4: average income  
- 5: below-average income  
- 6: very low income  

### 2.5 KK_KUNDENTYP  
Customer activity type over the previous year.  
- -1: missing  
- 1: regular customers  
- 2: active customers  
- 3: new customers  
- 4: occasional customers  
- 5: inactive customers  
- 6: passive customers  

### 2.6 W_KEIT_KIND_HH  
Likelihood that children live in the household.  
- -1 or 0: unknown  
- 1: highly likely  
- 2: very likely  
- 3: likely  
- 4: average probability  
- 5: unlikely  
- 6: very unlikely  

### 2.7 WOHNDAUER_2008  
Length of residence at the address.  
- -1 or 0: unknown  
- 1: under 1 year  
- 2: 1–2 years  
- 3: 2–3 years  
- 4: 3–4 years  
- 5: 4–5 years  
- 6: 5–6 years  
- 7: 6–7 years  
- 8: 7–10 years  
- 9: more than 10 years  

***

## 3. Building-level attributes

### 3.1 ANZ_HAUSHALTE_AKTIV  
Number of active households in the building; zero is used where values are missing.  

### 3.2 ANZ_HH_TITEL  
Number of households in the building that include at least one person with an academic title.  

### 3.3 GEBAEUDETYP  
Type of building and whether residential, commercial, or mixed.  
Codes distinguish residential-only buildings, mixed-use buildings with or without known households/companies, and business-only buildings; -1 or 0 represent missing or unknown classifications.  

### 3.4 KONSUMNAEHE  
Proximity of the building to nearby points of sale (PoS), measured by grid size.  
Values from 1 to 6 indicate decreasing closeness to at least one consumption cell; 7 indicates no consumption cell within 10 km.  

### 3.5 MIN_GEBAEUDEJAHR  
Earliest year the building appears in the database; 0 marks missing entries.  

### 3.6 OST_WEST_KZ  
Location relative to former East/West Germany.  
- -1: unknown  
- O: East (former GDR)  
- W: West (former FRG)  

### 3.7 WOHNLAGE  
Residential quality or rural indicator for the building’s surroundings.  
- -1: missing  
- 0: no score computed  
- 1: very good location  
- 2: good  
- 3: average  
- 4: poor  
- 5: very poor  
- 7: rural  
- 8: new construction in rural area  

***

## 4. RR4 micro-cell attributes

### 4.1 CAMEO_DEUG_2015  
German CAMEO wealth and life-stage classification at a coarse level.  
Codes range from 1 (upper class) to 9 (urban working class), with -1 or X for unknown.  

### 4.2 CAMEO_DEU_2015  
Fine-grained German CAMEO segments that combine wealth and life stage (e.g., “Wealthy Best Ager”, “Career & Family”, “Young & Mobile”). Letter–number codes describe distinct lifestyle clusters; XX represents unknown.  

### 4.3 CAMEO_INTL_2015  
International CAMEO mapping of wealth and life stage.  
Two-digit combinations (11–55) represent bands of affluence (wealthy, prosperous, comfortable, less affluent, poorer) crossed with family stage (pre-family, young children, school-age children, older families, retired). -1 or XX indicate missing values.  

***

## 5. RR3 micro-cell attributes

### 5.1–5.4 KBA05_ANTG1–KBA05_ANTG4  
Relative share of different building sizes (1–2, 3–5, 6–10, and 10+ family homes) within a microcell.  
Values indicate absence, low, average, high, or very high prevalence; -1 denotes unknown.  

### 5.5 KBA05_BAUMAX  
Most common building type in the microcell, distinguishing small to large multi-family homes and business buildings; -1 or 0 indicate missing data.  

### 5.6 KBA05_GBZ  
Total number of buildings in the microcell, grouped into ordered categories ranging from 1–2 buildings up to 23 or more, with -1 or 0 as unknown.  

***

## 6. Postcode-level attributes

### 6.1 BALLRAUM  
Distance from the postcode area to the nearest metropolitan center, categorized from less than 10 km to more than 100 km; -1 denotes unknown.  

### 6.2 EWDICHTE  
Household density per square kilometer, divided into six bands from sparse (fewer than 34 households) to very dense (more than 999 households); -1 indicates missing.  

### 6.3 INNENSTADT  
Proximity to the city center, from “in the city center” to “more than 40 km away”; -1 marks unknown values.  

***

## 7. RR1 regional attributes

### 7.1 GEBAEUDETYP_RASTER  
Ratio of residential to commercial activity in a cell, with categories from predominantly business to predominantly residential.  

### 7.2 KKK  
Regional purchasing power index.  
- -1 or 0: unknown  
- 1: very high  
- 2: high  
- 3: average  
- 4: low  

### 7.3 MOBI_REGIO  
Regional mobility level, from very high to none (values 1–6).  

### 7.4 ONLINE_AFFINITAET  
Estimated online affinity, scaled from 0 (none) to 5 (very high).  

### 7.5 REGIOTYP  
Neighborhood type classification, ranging from upper class and conservative regions to lower-middle-class worker areas and marginalized groups; -1 or 0 indicate missing values.  

***

## 8. PLZ8 macro-cell attributes

### 8.1 KBA13_ANZAHL_PKW  
Number of registered cars in the PLZ8 macro region.  

### 8.2–8.5 PLZ8_ANTG1–PLZ8_ANTG4  
Share of buildings by size category (1–2, 3–5, 6–10, 10+ family houses) in the PLZ8 region, with codes analogous to the KBA05_ANTG* variables.  

### 8.6 PLZ8_BAUMAX  
Dominant building type in the PLZ8 area, mirroring the structure of KBA05_BAUMAX.  

### 8.7 PLZ8_HHZ  
Number of households in the PLZ8 region, grouped from fewer than 130 to more than 849 households; -1 indicates missing data.  

### 8.8 PLZ8_GBZ  
Number of buildings in the PLZ8 region, categorized from fewer than 60 to more than 449 buildings; -1 stands for unknown.  

***

## 9. Community-level attributes

### 9.1 ARBEIT  
Local unemployment level, from very low to very high, with -1 or 9 as unknown.  

### 9.2 ORTSGR_KLS9  
Community size, ranging from fewer than 2,000 residents to more than 700,000 residents, with -1 as missing.  

### 9.3 RELAT_AB  
Unemployment rate in the community relative to its wider county, using the same very low–very high scale as ARBEIT, and -1 or 9 for unknown values.  
