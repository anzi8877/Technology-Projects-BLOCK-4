
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** (e.g., AWS, Azure/Microsoft, Google, Equinix, Digital Realty, OVH) and
- **One digital platform** (e.g., YouTube, Instagram, Netflix, TikTok, X, or a generative‑AI service).

> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

---

## 1) Executive summary (≈150 words)
*Give one‑sentence findings for (a) the data-centre operator or (b) the digital platform. State the single most impactful improvement you recommend to each, with one reason why it would help.*
a) 
---

## 2) Case A — Data‑centre operator: <Operator name>

### 2.1 What they report (energy, carbon by scope, water)
*Bullet the most recent **quantitative** facts the operator discloses. Include any notes on Scope 1/2/3, renewable/clean‑power strategy, and **water** (e.g., WUE or water‑reduction initiatives). Each item should end with an inline citation link.*

- Example: "Scope 2 (location‑based) trend in region X …" (source)
- Example: "Water reporting / WUE (if published) …" (source)

### 2.2 LB vs MB in practice (2–4 sentences)
*Explain the difference between **location‑based (LB)** and **market‑based (MB)** emissions for electricity, and why LB is the right view for **engineering choices** (region/time). If available, add one sentence referencing your operator’s cloud carbon tooling (e.g., AWS CCFT, Google Carbon Footprint, Azure Carbon Optimisation) and what it shows.*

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

• For the operator (Microsoft Azure): 

Build upon the metro-level disclosures in the 2026 Environmental Sustainability Report by exposing real-time, region-level location-based (LB) carbon intensity and Water Usage Effectiveness (WUE) metrics directly within the Azure Carbon Optimization API [1, 3]. Currently. 

Offering hourly marginal grid signals and explicit "carbon-aware compute slots" will enable high-density AI tenants to shift non-urgent workloads away from fossil-heavy peak grid windows and water-stressed regions this year.

• LB (Location-Based): Grid emissions accounting based on average regional power grid emission factors rather than contractual clean energy purchases.

• MB (Market-Based): Emissions accounting that reflects specific electricity contracts, Power Purchase Agreements (PPAs), and Renewable Energy Certificates (RECs) [2, 5].

• WUE (Water Usage Effectiveness): A sustainability metric measuring a data center's annual site water usage (in liters) divided by its IT equipment energy consumption (in kWh).(https://www.microsoft.com/en-us/corporate-responsibility/topics/sustainability/report/?googsrc=ai-uk
![Transforming datacenter water efficiency](https://www.microsoft.com/en-us/microsoft-cloud/blog/wp-content/uploads/2024/07/Screenshot-2024-07-24-090549.png)

• For the platform (OpenAI / ChatGPT): 

Implement default carbon- and water-aware workload routing for asynchronous and heavy agentic tasks (such as deep research or long-horizon Codex jobs), which consume nearly ten times more electricity than median text queries [6, 7]. 

OpenAI should dynamically shift these delay-tolerant jobs to cloud regions utilizing closed-loop cooling and low-carbon grids during off-peak hours .

(LB) emissions data alongside Water Usage Effectiveness (WUE) to give customers the exact metrics needed to route workloads toward cleaner, less water-stressed grids.

Second, introduce discounted "carbon-aware" compute tiers that automatically shift flexible batch jobs and model training to low-carbon windows on the local grid. 

 https://sustainableaigroup.com/openai-dec2026

• Carbon-Aware Scheduling: Shift non-urgent workloads—such as model training, fine-tuning, and batch API jobs—to times and data center regions with high renewable energy availability.

• Lightweight Model Routing: Automatically direct routine queries to smaller, distilled models and offer optional "eco-mode" toggles for concise outputs without sacrificing response quality.

• Granular Impact Reporting: Publish transparent, query-level energy and water consumption metrics to foster accountability and help users make sustainable choices.
![Carbon aware computing for datacenters](https://luiscruz.github.io/green-ai/img/radovanovi-carbon.svg)


