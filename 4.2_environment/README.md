
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** (e.g., AWS, Azure/Microsoft, Google, Equinix, Digital Realty, OVH) and

- Data-centre operator: Google
   
- **One digital platform** (e.g., YouTube, Instagram, Netflix, TikTok, X, or a generative‑AI service).

- Digital platform: YouTube



> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

---

## 1) Executive summary (≈150 words)


Data centres and digital platforms consume large amounts of electricity and water, creating environmental challenges. This report examines Google's data centres and YouTube's digital services to understand their environmental impacts.

Google has made progress in renewable energy and water replenishment, but its increasing electricity demand remains a major concern. In 2025, Google's data centres consumed approximately 42.4 million MWh of electricity.

YouTube also depends on large-scale computing and network infrastructure to deliver video content to millions of users. However, YouTube does not publish a separate environmental footprint, making its individual impact difficult to measure.

The most important improvement for Google would be to increase the use of carbon-free electricity at every hour of the day. For YouTube, improving video delivery efficiency and using lower-carbon computing regions could reduce environmental impacts without affecting viewing quality.

 

---

## 2) Case A — Data‑centre operator: <Operator name>

### 2.1 What they report (energy, carbon by scope, water)

   Google publishes annual environmental reports containing information about electricity consumption, greenhouse gas emissions and water usage.

   The following figures are from Google's 2026 Environmental Report, covering the 2025 reporting year.

Energy consumption:

 -Google's data centres consumed approximately 42,415,800 MWh of electricity in 2025.
 -Total electricity consumption across Google was approximately 43,586,600 MWh.
 -Google matched 100% of its annual electricity consumption with renewable energy             purchases in 2025. However, this does not mean that every hour of electricity was          carbon-free.
 -Google contracted more than 12 GW of additional clean energy in 2025.

Carbon emissions:

Google reports emission under three scopes:

 - Scope 1: 86,100 tones of  CO₂ equivalent (tCO₂e) in 2025, mainly from fuel, heating and     refrigerant leakage.
 - Scope 2(location-based): 15,148,700 tCO₂e.
 - Scope 2(market-based): 2,815,000 tCO₂e, mainly associated with its supply chain and         other indirect activities.

  Water consumption:

  -Google's data centres withdrew approximately 13,562 million gallons of water in 2025.
  -They consumed approximately 10,523 million gallons of water.
  -Google replenished approximately 7,717 million gallons of freshwater, equal to 78% of       its reported freshwater consumption for replenishment purposes.
  -Google also uses water-efficiency measures to reduce the amount of water needed for         cooling.

   These figures show the Google is investing in renewable energy and water conservative,      but its growing infrastructure continues to create environmental pressure.
   

### 2.2 LB vs MB in practice (2–4 sentences)


### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
*Discuss siting/latency vs. carbon trade‑offs and **water** considerations (evaporative vs air/refrigerant cooling; potential **peak‑day water spikes**). Cite at least **two** sources here.*

---

## 3) Case B — Digital platform: <Platform name>

### 3.1 What’s public (policies, metrics)
*Summarise what the platform or its parent company reports about energy/carbon (by scope where applicable) and any relevant targets or initiatives. Use concrete numbers where possible and cite.*

### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
*Identify the dominant workloads (e.g., video streaming vs. AI inference) and describe **one** realistic way to reduce LB emissions **without harming user experience** (e.g., time‑shifting non‑urgent batch work, region choice for background analytics, demand‑shaping during dirty hours). Cite at least one supporting source.*

### 3.3 Water awareness (3–5 sentences)
*If the platform operates first‑party data centres (or relies heavily on hyperscalers in water‑stressed regions), note potential WUE/peak‑day implications. If no data is available, state that and explain what should be reported.*

---

## 4) Two concrete recommendations (≈150–200 words total)
- **For the operator**: *Write 2–4 sentences. Make it specific, feasible this year (e.g., expand region‑level LB transparency; heat‑reuse; publish WUE and peak‑day capacity; carbon‑aware job slots).*  
- **For the platform**: *Write 2–4 sentences. Example themes: default carbon‑aware scheduling for non‑urgent tasks; nudge background jobs to low‑carbon regions; lightweight formats/bitrates at no QoE loss; publish more granular impact data.*

---

## References (numbered list with links)
*List every source you cited, as a numbered list. Use direct links to official reports or reputable analyses. Example:*  
1. *Organisation/Report title (Year).* [Link](https://example.org)  
2. *Provider tool or dashboard doc.* [Link](https://example.org)

> **Tips**: Prefer recent operator/platform sustainability reports; electricity‑sector analyses (e.g., IEA/EIA); major cloud carbon‑tool docs (AWS CCFT / Google Carbon Footprint / Azure Carbon Optimisation). Match each number to an inline citation in the text like this: `[1]`.

---

## Optional appendix (delete if unused)
- **Figure A1**: *Intensity vs time for two regions with your recommended window highlighted.*
- **Data extraction notes**: *Where you pulled numbers from (page/table), any assumptions.*
- **Glossary (one‑liners)**: *LB, MB, WUE, Scope 1/2/3.*

---

### Formatting hints (delete after drafting)
- Use short paragraphs, bullets, and tables sparingly for clarity.
- Keep units consistent (e.g., gCO₂/kWh; kgCO₂). If you compute anything, show the formula.
- Prefer **location‑based** data for comparisons across regions/times; mention MB only to explain the accounting difference.
- Avoid vague claims (e.g., “green”, “sustainable”) unless backed by a specific metric and citation.
