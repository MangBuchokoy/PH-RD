# Philippine Research & Development (R&D) Appropriations vs. GDP (FY2000–FY2026)

An exploratory data analysis examining 27 years of Philippine General Appropriations Act (GAA) budget allocations for Research and Development (R&D) alongside World Bank / UNESCO macroeconomic indicators and ASEAN peer benchmarks.

---

## 📖 Background & Motivation

I commend the initiative of **[BetterGov.ph](https://bettergov.ph/)** in making open government datasets accessible for public analysis. 

This exploration was sparked after stumbling upon an *Inquirer.net* article—*[PH research spending among lowest in Southeast Asia](https://newsinfo.inquirer.net/2331664/ph-research-spending-among-lowest-in-southeast-asia)*—which concluded with a compelling takeaway:

> *"For an upper-middle-income economy like the Philippines, investment in research and development is essential so it can move beyond producing and consuming what others invent and build an economy capable of creating the knowledge, technologies, and industries that generate lasting prosperity."*

Motivated by that insight, I wanted to explore the numbers further by cross-referencing the **BetterGov.ph GAA Dataset (FY2000–FY2026)** with **World Bank / UNESCO Institute for Statistics (UIS)** data to see how public R&D appropriations have evolved relative to the country's economic growth and regional peers.

---

## 📐 Official Definition & Framework (PSA)

Per **Philippine Statistics Authority (PSA) Board Resolution No. 01, Series of 2017 - 132**, **[R&D Expenditure](https://psa.gov.ph/content/rd-expenditure)** is defined as:

> *"Expenses or costs incurred (based on the 'accrual' accounting approach) by a particular R&D institution or unit in implementing the R&D project/activity during a specific reference period. It includes all expenses or costs that are paid/payable/committed/obligated, whatever the sources of funds are. The Philippine Government R&D expenditures can be classified into the following items of expenditure, i.e., personal services, maintenance and other operating expenses and capital outlay."*

### Operational Notes & Formula
* **Alignment with International Standards:** In the operationalization of R&D expenditure, accounting terms such as **PS** (Personal Services), **MOOE** (Maintenance and Other Operating Expenses), and **CO** (Capital Outlay) are used, as these are standard in the Philippine Government setting. These correspond closely to **"intramural expense"** as suggested by the **OECD Frascati Manual**, covering both current costs (labor and other operating costs) and capital costs.
* **Private Sector Survey Coverage:** For private establishments, the R&D Survey began gathering MOOE in 2003, with the PS component added in 2005.
* **Formula:**
  > **R&D Expenditure = PS + MOOE + CO**

---

## 🔍 Methodology & Data Pipeline

Using **DuckDB** to query the remote Hugging Face Parquet file directly and **Pandas / Matplotlib / Seaborn** for transformation and visualization, the notebook executes the following workflow:

1. **Macroeconomic & Peer Benchmarks (World Bank / UNESCO UIS):**
   * Extracted Philippine Nominal GDP (Current PHP & USD), Real GDP Growth, and Actual Gross Domestic Expenditure on R&D (`GB.XPD.RSDV.GD.ZS`) from 2000 to 2025, with a 2026 Nominal GDP projection (~₱30.22T).
   * Compiled regional benchmarks across ASEAN peers (Singapore, Malaysia, Thailand, Vietnam, Indonesia) and income-group averages (Lower-Middle Income, Upper-Middle Income, East Asia & Pacific, and World Average).
2. **GAA Line-Item Tagging (FY2000–FY2026):**
   * Queried atomic budget records across programmed and automatic appropriations while respecting historical dataset grain structures (`2000–2008` partial coverage, `2009–2019` program/object grain, and `2020–2026` granular extract scope).
   * Categorized public R&D appropriations into four mutually exclusive institutional buckets:
     1. **DOST System:** Department of Science and Technology and attached agencies/councils.
     2. **State Universities & Colleges (SUCs):** Research, R&D, and innovation programs within SUCs.
     3. **Department of Agriculture (DA) & Attached Institutes:** Including PhilRice (even when categorized under BSGC), Philippine Carabao Center (PCC), and PHilMech.
     4. **Other Agencies:** Functional R&D across DOH-RITM, DENR-ERDB, NEDA-PIDS, CHED, DND (Self-Reliant Defense), DepEd, and UACS object code `50207020` (*Research, Exploration and Development Expenses*).
3. **Handling Historical Anomalies:**
   * Flagged reenacted budget years (**FY2001, FY2004, FY2006**) and forward-filled missing line-item breakdowns where appropriate (such as the FY2014 summary gap) to maintain a continuous 27-year effective series.

---

## 📊 Comprehensive Explanation of the Data & Visualizations

### 1. Nominal R&D Appropriations vs. Nominal GDP (2000–2026)
![Philippines Research Appropriations vs Nominal GDP](charts/01_rd_appropriations_trend.png)
* **The Big Picture:** Between 2000 and 2026, Philippine Nominal GDP expanded more than eightfold—from **₱3.70 trillion** in 2000 to **₱28.01 trillion** in 2025, and a projected **₱30.22 trillion** in 2026. Over the same span, combined government-wide R&D appropriations rose from **₱22.47 billion in FY2019** to **₱55.87 billion in FY2026**.
* **DOST as the Institutional Anchor:** The Department of Science and Technology (DOST) remains the primary driver of public science spending, growing from **₱20.02 billion (FY2019)** to **₱32.12 billion (FY2026)**. However, looking at nominal peso increases alone creates an optical illusion of massive growth: while the peso figures rose alongside inflation and overall budget expansion, R&D failed to claim a larger share of the national economic pie.

### 2. R&D Intensity (% of GDP) vs. Actual GERD & UNESCO Benchmark
![Philippine R&D Budget Intensity vs Actual GERD](charts/02_rd_pct_gdp_vs_unesco.png)
* **Stagnation Far Below the 1.0% UNESCO Target:** UNESCO recommends that developing nations invest at least **1.0% of GDP** in R&D to achieve sustainable, innovation-driven growth. Across nearly two decades of modern GAA records, combined Philippine public R&D appropriations have remained flatlined between **0.16% and 0.20% of GDP** (standing at **0.185% in FY2026**). DOST's entire budget alone accounts for roughly **0.10%–0.11% of GDP**.
* **Public vs. Total National Spending (GERD):** In years where World Bank / UNESCO UIS national R&D surveys were conducted (such as **0.32% in 2018** and **0.28% in 2020**), actual Gross Domestic Expenditure on R&D (GERD) exceeded GAA appropriations by **0.08% to 0.14% of GDP**. That gap represents R&D funded by private corporations, higher education internal funds, and non-profits. Because private-sector R&D in the Philippines remains modest compared to industrialized peers, weak public R&D investment leaves total national R&D at less than a third of the UNESCO benchmark.

---

## 🎯 The 1.0% R&D-to-GDP Benchmark (UNESCO & SDG 9.5)

### What the 1.0% Benchmark Means
UNESCO’s science policy guidance has long encouraged countries—especially developing economies—to allocate a minimum of **1.0% of GDP** to R&D as a baseline for building scientific and technological capability. This benchmark is used in global monitoring of **Sustainable Development Goal (SDG) 9.5**, which focuses on enhancing scientific research and upgrading technological capacity, a monitoring role reinforced in the [2026 UNESCO Institute for Statistics (UIS) R&D Data Release](https://www.uis.unesco.org/en/2026-rd-data-release).

### How Global R&D Spending Compares
* **Low- and Middle-Income Economies:** Many invest well below 1.0% of GDP in R&D.
* **High-Performing Economies:** Innovation leaders (such as South Korea, Israel, and several EU member states) routinely exceed **3.0%–4.0% of GDP**, according to World Bank and UNESCO-linked datasets.
* **Denominator Effects (Post-COVID-19):** After the COVID-19 pandemic, several countries experienced mechanical spikes in their R&D-to-GDP ratios caused by shrinking GDP rather than increased funding—highlighting the need for stable, multi-year monetary commitments rather than relying on ratio fluctuations.

### Why UNESCO Uses the 1.0% Guideline
Rather than a legal mandate, the 1.0% threshold serves as a strategic policy signal across three areas:
* **Build Scientific Capacity:** Countries below 1.0% often struggle to sustain research institutions, innovation ecosystems, and STEM talent pipelines.
* **Support Economic Development:** Sustained R&D investment correlates strongly with long-term productivity growth and technological competitiveness.
* **Track SDG 9.5 Progress:** The 1.0% benchmark helps identify structural gaps in research infrastructure and researcher density.

### Relevance for the Philippines
UNESCO’s 1.0% benchmark is frequently cited in Philippine science policy discussions and national development plans. Because Philippine R&D intensity has historically remained well below 1.0% (hovering at **0.28% total GERD** and **0.185% public GAA appropriations**), closing this gap remains one of the central benchmarks for transitioning toward an innovation-driven upper-middle-income economy.

### 3. Top Departments by R&D-Tagged Appropriations (FY2020–FY2026)
![Top 10 Departments by R&D Appropriations](charts/03_top_rd_agencies_breakdown.png)
* **Cumulative Multi-Agency Distribution:** Summing granular R&D appropriations across **FY2020–FY2026** reveals how heavily concentrated public R&D is within three primary engines:
  1. **DOST (₱178.4B):** Funds the seven sectoral R&D institutes, regional S&T centers, grants-in-aid, and STEM scholarships (PSHS and SEI).
  2. **Department of Agriculture / DA (₱32.6B):** Funds crop breeding, livestock genetics, soil health, fisheries, and post-harvest mechanization—supplemented by **₱5.6B under BSGC**, which largely supports the Philippine Rice Research Institute (PhilRice).
  3. **State Universities and Colleges / SUCs (₱26.8B):** Finances university-based research centers, faculty research grants, and regional innovation hubs across the archipelago.
* **Supporting Line Agencies:** Beyond the top three, targeted research allocations appear in **DepEd (₱9.5B)**, **DOH (₱2.6B, including RITM)**, **DENR (₱2.5B, including ERDB)**, **DND (₱2.4B, Self-Reliant Defense Posture R&D)**, **NEDA (₱1.9B, including PIDS policy research)**, and **CHED (₱1.2B)**.

### 4. Expense Class Composition: `PS + MOOE + CO` (2015–2026)
![Composition of Philippine R&D Appropriations by Expense Class](charts/04_rd_expense_class_mix.png)
* **Where Every R&D Peso Goes:** Applying PSA's `PS + MOOE + CO` breakdown reveals the operational anatomy of Philippine research budgets:
  * **MOOE (Maintenance and Other Operating Expenses):** Forms the largest slice every year. In R&D budgeting, MOOE funds competitive research grants, laboratory supplies, field trials, scholarships, and project execution.
  * **PS (Personal Services):** Covers permanent salaries and benefits of government scientists, researchers, engineers, and technical staff. Its relatively gradual growth reflects strict government plantilla caps, forcing many R&D projects to hire contractual researchers under MOOE instead of offering stable career tracks.
  * **CO (Capital Outlay):** Funds laboratory buildings, supercomputers, testing facilities, and specialized equipment. Spikes in CO correspond to targeted infrastructure rollouts, while dips signal periods where researchers must operate with aging facilities.

### 5. ASEAN & Income-Peer R&D Trajectory (2000–2023)
![ASEAN & Income-Peer R&D Intensity Trajectory](charts/05_asean_peer_rd_comparison.png)
* **Falling Behind Regional Neighbors:** While the Philippines hovered around **0.28% of GDP** (tied with **Indonesia at 0.28%**), regional neighbors aggressively scaled their R&D ecosystems over the last two decades:
  * **Singapore (1.81%)** and **Malaysia (1.01%)** crossed or sustained the 1.0%+ threshold, anchoring high-value semiconductor, biotech, and precision manufacturing exports.
  * **Thailand (0.94%)** nearly quadrupled its R&D intensity from ~0.24% in 2000 to approach the 1.0% mark through coordinated agro-industrial and manufacturing R&D incentives.
  * **Vietnam (0.42%)** overtook the Philippines and continues to climb rapidly as a global electronics and manufacturing hub.
* **The Middle-Income Trap Warning:** The Philippines aspires to transition into an **Upper-Middle Income** economy, yet its R&D intensity (0.28%) is nearly **half the Lower-Middle Income average (0.55%)** and **more than seven times lower than the Upper-Middle Income average (2.01%)**.

### 6. Institutional Composition Over Time (2009–2026)
![Institutional Composition of Philippine Public R&D Appropriations](charts/06_institutional_rd_stack.png)
* **Diversification in Recent Budgets:** Between 2009 and 2019, public R&D was almost synonymous with DOST. From 2020 through FY2026, appropriations visibly broadened across **DA/PhilRice**, **SUCs**, and functional line agencies—demonstrating growing recognition that R&D cannot sit inside a single department alone, even if total spending as a share of GDP remains underfunded.

---

## 🇵🇭 Why This Impacts Every Filipino

R&D budgets are often dismissed as abstract numbers meant only for scientists in laboratories. In reality, **underinvesting in R&D directly affects the daily cost of living, job quality, and resilience of every Filipino household**:

1. **Food Prices & Agricultural Productivity:** When the Philippines underinvests in agricultural R&D—such as climate-resilient rice and corn varieties, soil rehabilitation, pest control, and post-harvest cold-chain tech—farm yields stagnate. Lower domestic yields force the country to rely heavily on food imports, leaving Filipino families vulnerable to global supply shocks and food inflation at the palengke and grocery store.
2. **Quality Jobs vs. Forced Migration (OFWs):** Economies that do not invent or own intellectual property remain trapped in low-margin assembly, raw material extraction, and basic service outsourcing. Without domestic R&D creating homegrown tech, biotech, and advanced manufacturing industries, Filipino engineers, nurses, data scientists, and researchers are forced to seek higher-paying opportunities abroad instead of building industries at home.
3. **Healthcare & Public Health Preparedness:** Local biomedical and pharmaceutical R&D—like the work done at DOH-RITM, UP Manila, and DOST-PCHRD—determines whether the Philippines can rapidly produce local diagnostic kits, track endemic diseases (like dengue and tuberculosis), and develop affordable therapeutics tailored to Filipinos rather than waiting in line for expensive imported medicines.
4. **Disaster Resilience & Climate Adaptation:** Sitting directly on the Pacific Typhoon Belt and Ring of Fire, the Philippines loses hundreds of billions of pesos annually to typhoons, floods, and droughts. Locally engineered early-warning systems (such as Project NOAH's Doppler radar and hazard mapping), flood-modeling tools, and resilient infrastructure designs save lives and prevent families from falling back into poverty after every storm.

---

## 🏛️ Debunking Anti-Research Rhetoric & Political Patronage

In October 2019, during a Senate budget hearing on the Department of Agriculture's proposed ₱150 million corn research allocation, Senator Cynthia Villar famously asked:

> *“Ako matalino akong tao pero hindi ko maintindihan yung research n’yo, lalo na ’yung farmer. Gusto ba nung farmer ’yung research? Hindi ba gusto nila tulungan n’yo sila?”*  
> *(Inquirer.net, Oct. 9, 2019 — "Villar hits DA for high budget on corn research: 'Baliw na baliw kayo sa research'")*

This mindset—pitting "practical help" against scientific research—is fundamentally flawed and historically backwards:

* **Farmers *Are* Helped *Because* of Research:** The very seeds, fertilizers, and farming techniques politicians like to hand out during photo-ops do not appear out of thin air—they are the direct products of decades of agricultural R&D. In fact, in the 1960s and 1970s, Filipino plant breeder **Dr. Ricardo Lantican** and his team at UP Los Baños discovered the genetic vulnerability behind Southern Corn Leaf Blight—research that literally averted a global corn crisis and saved millions of farmers' livelihoods worldwide.
* **Dole-Outs Without R&D Breed Dependency:** Giving farmers imported seeds or one-off machinery without localized R&D on soil health, pest resistance, and climate adaptation is a temporary band-aid. When a new pest or drought hits, untailored seeds fail, leaving farmers deeper in debt.
* **True Progress Requires R&D, Not Patronage:** One of the true pillars of national progress is sustained **Research and Development**, not political patronage funding allocations like **ayuda dole-outs, pork-barrel infrastructure inserts (such as unprogrammed flood-control projects and congressional initiatives), or short-term electioneering giveaways** designed to keep citizens dependent on politicians rather than empowering industries to stand on their own.

---

## 🚀 Moving Forward

To break out of the 0.18% public R&D trap and move the Philippines toward a knowledge-driven economy, concrete policy and institutional shifts are needed:

1. **Legislate a Progressive R&D Floor Toward 1.0% of GDP:** Establish a multi-year fiscal commitment scaling combined public R&D appropriations from **0.185% toward at least 0.50% of GDP by 2030**, paired with tax incentives and co-financing grants to crowd in private-sector R&D to reach the **1.0% UNESCO benchmark**.
2. **Reform Procurement & Grant Disbursement Rules:** Shield scientific procurement from rigid, one-size-fits-all bidding rules (RA 9184 / RA 12009 bottlenecks) that delay specialized laboratory reagents and equipment by months or years, causing researchers to miss planting seasons or research windows.
3. **Create Permanent Career Tracks for Filipino Scientists:** Expand government plantilla positions and competitive compensation under the *Magna Carta for Scientists* and *Balik Scientist Program* so researchers are not trapped in precarious, delayed contractual cycles funded purely out of MOOE.
4. **Strengthen Industry–Academe–LGU Technology Transfer:** Bridge the "valley of death" between university prototypes and commercial adoption by funding regional technology business incubators (TBIs), agricultural extension workers, and MSME modernization programs so research outputs directly reach local farmers, fisherfolk, and entrepreneurs.
5. **Institutionalize Open Budget Tracking:** Maintain granular, machine-readable UACS tagging of R&D appropriations across all departments (not just DOST) so citizens, journalists, and policymakers can audit whether R&D pesos actually reach laboratories and field stations—and protect them from arbitrary budget cuts.

---

## 📁 Repository Structure

```text
├── notebooks/
│   └── ph_rd_appropriations_vs_gdp.ipynb       # Full DuckDB + Python analysis & plotting code
├── data/
│   ├── ph_research_budget_vs_gdp_2000_2026.csv # Merged GAA & macro dataset (2000–2026)
│   └── asean_global_rd_benchmarks_2000_2025.csv# Reshaped World Bank / UNESCO peer data
├── charts/
│   ├── 01_rd_appropriations_trend.png
│   ├── 02_rd_pct_gdp_vs_unesco.png
│   ├── 03_top_rd_agencies_breakdown.png
│   ├── 04_rd_expense_class_mix.png
│   ├── 05_asean_peer_rd_comparison.png
│   └── 06_institutional_rd_stack.png
└── README.md
```

---

## 📚 Data Sources & Citation

1. **Philippine General Appropriations Act (GAA), FY2000–FY2026** — Provided by [BetterGov.ph](https://huggingface.co/datasets/bettergovph/gaa-2000-2026):

   ```bibtex
   @misc{bettergov_gaa_2000_2026,
     title        = {Philippine General Appropriations Act (GAA), FY2000--FY2026},
     author       = {{BetterGov.ph}},
     year         = {2026},
     howpublished = {\url{https://huggingface.co/datasets/bettergovph/gaa-2000-2026}}
   }
   ```

2. **World Bank / UNESCO Institute for Statistics (UIS):**
   * Research and development expenditure (% of GDP): `GB.XPD.RSDV.GD.ZS`
   * GDP (current LCU & current US$): `NY.GDP.MKTP.CN`, `NY.GDP.MKTP.CD`

3. **Philippine Statistics Authority (PSA):**
   * [PSA Definition of R&D Expenditure](https://psa.gov.ph/content/rd-expenditure) (PSA Board Resolution No. 01, Series of 2017 - 132)

---

## 💬 Note & Transparency

This is a personal exploration that I wanted to share openly—**any comments, corrections, and feedback are very welcome!**

I utilized the aid of AI in this work and will not pretend complete independence in doing this, because the data will speak similarly whether you use AI or not at any rate. What matters most is making public budget data transparent, reproducible, and accessible for meaningful discussion.
