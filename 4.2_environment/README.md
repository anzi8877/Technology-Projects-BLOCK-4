
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

- **One data‑centre operator** ( Azure/Microsoft) and
- **One digital platform** (generative‑AI service ChatGpt).
---

## 1) Executive summary (≈150 words)
*Give one‑sentence findings for (a) the data‑centre operator or (b) the digital platform. State the single most impactful improvement you recommend to each, with one reason why it would help.*
a) creating “heat islands,” warming the land around them by up to 16 degrees Fahrenheit, and making life hotter for more than 340 million people. - Relocate more deep in the ocean to not disturb people around
b)  Digital platforms consume significant energy through data centers and devices, generate electronic waste, and influence consumption patterns, contributing to long-term environmental strain on resources and climate. - Organize utilization with another way to not destroying a planet 

---

## 2) Case A — Data‑centre operator: <Azure/Microsoft>
![Project Screenshot](https://fiverr-res.cloudinary.com/images/t_main1,q_auto,f_auto,q_auto,f_auto/gigs/243575921/original/96d7a9deb81db8ff46c1ff39b4fb60b073b3ebf3/support-microsoft-azure-cloud.jpg)

### 2.1 What they report (energy, carbon by scope, water)
Scope 1, 2, and 3 Emissions: Microsoft has committed to disclosing its greenhouse gas emissions in accordance with the GHG Protocol, including direct (Scope 1), indirect (Scope 2), and value chain emissions (Scope 3).
https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/msc/documents/presentations/CSR/2025-Microsoft-Environmental-Data-Fact-Sheet-PDF.pdf

Water Management Initiatives: Microsoft has developed Water Copilot, an AI-powered tool that helps water managers in Johannesburg and across the Limpopo River Basin make informed decisions regarding water use and management.
https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/msc/documents/presentations/CSR/2024-Environmental-Sustainability-Report-Data-Fact.pdf

Renewable Energy Procurement: Microsoft has achieved a milestone by matching 100% of its annual global electricity consumption with renewable energy by 2025, contracting 40 gigawatts of new renewable energy supply across 26 countries.
https://www.microsoft.com/en-us/corporate-responsibility/topics/sustainability/report/


### 2.2 LB vs MB in practice (2–4 sentences)

![Project Screenshot](https://images.weserv.nl/?url=emissionsintelligence.com/wp-content/uploads/2024/12/location-based-vs-market-based-emissions-image.png)

Location-based (LB) vs Market-based (MB) electricity emissions
The key difference is what the emissions calculation represents:

Location-based (LB): Measures the average emissions intensity of the electricity grid in the physical region where electricity is consumed.

Market-based (MB): Measures emissions based on the electricity purchasing arrangements and contractual instruments used by the organisation (e.g. renewable electricity tariffs, Power Purchase Agreements (PPAs), and Energy Attribute Certificates).

Cloud carbon management tools, such as AWS Customer Carbon Footprint Tool (CCFT), can complement this approach by providing visibility into cloud-related emissions, but physical grid decarbonisation and engineering optimisation should still be assessed using location-based, region- and time-specific electricity emissions factors
https://aws.amazon.com/about-aws/whats-new/2026/03/aws-launches-sustainability-console

### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
Microsoft Azure's data centre strategy needs to balance three interconnected factors: where computing capacity is located, the carbon intensity of the electricity supplying it, and the water and energy required to cool it.
Latency and proximity: Locating Azure infrastructure close to customers reduces network distance and can improve response times. This is particularly important for real-time applications, financial services, industrial systems and AI inference.
Electricity carbon intensity: Different Azure regions operate on different electricity grids. Regions with greater renewable and low-carbon generation can have lower location-based emissions.
Grid capacity and reliability: Access to sufficient electricity, transmission infrastructure and reliable connections is essential for large-scale AI and cloud infrastructure.
Workload flexibility: Training, batch processing and other non-time-critical workloads can potentially be scheduled or located in regions with lower-carbon electricity.

https://committees.parliament.uk/writtenevidence/164856/html/
https://datacenters.microsoft.com/sustainability/efficiency/
![Project Screenshot](https://tse3.mm.bing.net/th/id/OIP.Kkl0ESE8Exc1L2zYLhd6swHaGQ?r=0&rs=1&pid=ImgDetMain&o=7&rm=3)
---
## 3) Case B — Digital platform: <Platform name>

### 3.1 What’s public (policies, metrics)

OpenAI has reported on the energy and carbon footprint of ChatGPT, providing estimates of electricity, water, and emissions associated with individual AI queries. The company has acknowledged the limitations of its study, which only represents a quarter of its inference capacity and is a snapshot from a single month. OpenAI aims to address the environmental costs of AI as its services become increasingly popular, with a focus on transparency and informed decision-making.
https://www.earthday.org/the-true-price-of-every-chatgpt-prompt/
https://windowsreport.com/openai-reveals-how-much-electricity-and-water-chatgpt-uses-per-query/
<img width="2048" height="1448" alt="image" src="https://github.com/user-attachments/assets/29781e10-dddf-43f1-9828-01112c76cb0c" />




### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
Time-Shifting Non-Urgent Batch Work: Schedule non-urgent workloads to run during off-peak hours when energy costs are lower.
Region Choice for Background Analytics: Optimize workloads by choosing regions with sustainable energy sources, such as those near renewable energy projects. Demand-Shaping During Dirty Hours: Adjust the timing of workloads to align with energy availability, minimizing peak energy consumption. 
https://docs.cloud.google.com/architecture/framework/sustainability/ai-ml-energy-efficiency
https://grokipedia.com/page/Environmental_impact_of_video_streaming_and_AI
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/b0c082f0-05c9-4bea-acbe-b52336fd3b42" />



### 3.3 Water awareness (3–5 sentences)

-OpenAI has divided water use into direct or indirect water usage. Indirect water consumption is defined as water used by power plants to produce electricity, and direct water consumption is defined as water used for cooling at data centres.
The average direct water consumption is 0.97 millilitres, but this is only the median for the data. At the US data centre sites, the median indirect water use is 0.91 millilitres per request, while the average is 11 millilitres per request.
https://www.livemint.com/ai/how-much-power-does-chatgpt-consume-per-prompt-openai-reveals-electricity-and-water-usage-11796900748726.html

<img width="1456" height="1019" alt="image" src="https://github.com/user-attachments/assets/6277928a-b491-494a-84a0-d24403251868" />

---

## 4) Two concrete recommendations (≈150–200 words total)
- **For the operator**: *Write 2–4 sentences. Make it specific, feasible this year (e.g., expand region‑level LB transparency; heat‑reuse; publish WUE and peak‑day capacity; carbon‑aware job slots).*  
- **For the platform**: *Write 2–4 sentences. Example themes: default carbon‑aware scheduling for non‑urgent tasks; nudge background jobs to low‑carbon regions; lightweight formats/bitrates at no QoE loss; publish more granular impact data.*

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


