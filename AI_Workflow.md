# EthioFresh | AI-use appendix and prompt log

This appendix documents the AI-assisted competitor monitoring workflow developed for the EthioFresh international marketing project. It records the research methodology, prompts, outputs, evidence verification, limitations and marketing decision-making process. This document was compiled with ChatGPT from the research conversation.

[Three research runs and comparison](EthioFresh_Competitor_Monitor_Runs_1-3.pdf) · [Course requirements](https://elysium4eva.github.io/marketing/syllabus.html)

## Research question and method

Can EthioFresh justify an installed price of USD 25,000 for a 1–2 tonne solar cold room in Ethiopia’s Meki-Batu corridor? The proposed export route is from China to Ethiopia.

| Item | Record |
| --- | --- |
| Tool | OpenAI ChatGPT with web search capabilities. The exact model version used for each research run was not recorded. |
| Inputs | Chapter 4.2 of the draft proposal, proposed price, product capacity, supplier leads, previous outputs and public sources. |
| Process | Three manually initiated AI-assisted research runs covering competitor verification, price benchmarking and change monitoring. |
| GitHub automation | GitHub Actions was configured and tested successfully. Automated AI research remained inactive because the API key was not configured. |

## Research record

| Run | Date | Selected output | Qualification |
| --- | --- | --- | --- |
| 1 | 17 Dec 2026 | Siram and Rinnah describe cold-room supply or installation. | The original direct-competitor classification was too strong. Equivalent solar equipment and local installations remain unverified. |
| 2 | 17 Dec 2026 | A Kenyan study reported USD 11,480–12,300 for a 2–4 tonne FreshBox room. Nine of 15 comparison cells remained unverified. | The price is historical. Delivery, duties and installation in Ethiopia remain unverified. The USD 20,000 general starting figure is not an InspiraFarms quote. |
| 3 | 23 Dec 2026 | Earlier Ethiopian installations, photovoltaic capacity and technical support were documented. No material change was identified over six days. | Only two distinct observation dates. The requested competitors.md was unavailable. Comparison used the proposal and previous tables. |

## Evidence verification record

The following table summarises the AI-assisted source checks, findings and limitations identified during the three research runs.

| Source | Research finding | Qualification and correction |
| --- | --- | --- |
| [Siram Trading PLC](https://siramplc.com/services/refrigeration-systems) | Commercial and industrial cold-room supply and installation confirmed. | Solar-powered refrigeration capability remains unverified. Classified as a potential competitor. |
| [Rinnah Thermal Comfort](https://rinnah.net/projects/) | Cold-room installation documented at Gondar University. | Agricultural solar refrigeration and comparable capacity remain unverified. |
| [InspiraFarms](https://www.inspirafarms.com/empowering-ethiopia-with-advanced-cold-room-solutions/) | Ethiopian partnership with MEETA announced on 20 March 2025. | Specific service coverage in Meki-Batu remains unverified. |
| [GIZ](https://energypedia.info/images/a/ac/Increasing_Crop_Yields_in_Rural_Ethiopia_GBE_Case_Study_GIZ_2023.pdf) | Six solar-powered refrigerated containers documented in Ethiopia. | Classified as a donor-funded precedent rather than a commercial competitor. |
| [Afric Froid](https://www.frigoindus.net/en/portfolio/solar-cold-room-container-giz/) | Equipment supplier for the Ethiopian GIZ pilot identified. | Commercial installed price remains unverified. |
| [FreshBox Kenya](https://efficiencyforaccess.org/wp-content/uploads/Assessment-of-the-Cold-Chain-Market-in-Kenya.pdf#page=26) | Published selling price of USD 11,480–12,300 for 2–4 tonne solar cold rooms. | Historical Kenyan benchmark. Ethiopian transportation and installation costs remain unverified. |
| [GreenPath Ethiopia](https://www.inspirafarms.com/portfolio-items/greenpath-food-ethiopia-doubles-organic-export-volume/) | Ethiopian cooling infrastructure installations documented in 2019 and 2020. | Packhouse floor area cannot establish usable cold-room storage tonnage. |
| Financial calculations | Five-year capital recovery requires approximately 59.3% occupancy for two tonnes and 118.5% for one tonne under identical assumptions. | Separate financial models are required for each product capacity. |

## Verification limitations

The research relied on publicly available supplier websites, institutional reports and published market assessments. Supplier claims require independent confirmation. Comparable Ethiopian installed-price quotations remain unavailable.

## Human decisions and reflection

### Pricing decision

The proposed installed price of USD 25,000 is retained as a provisional financial assumption for the two-tonne configuration. Published regional benchmarks demonstrate considerable price variation. Consequently, Ethiopian supplier quotations are required before establishing a final commercial selling price.

### Competitor classification

The initial classification of Siram Trading PLC and Rinnah Thermal Comfort PLC as direct competitors requires qualification. Both companies offer refrigeration services, but their ability to supply equivalent solar-powered horticultural cold rooms remains unverified. They are therefore treated as potential competitors in the research analysis.

### Financial evaluation

The AI-assisted sensitivity analysis identified a significant limitation in applying identical financial assumptions to different storage capacities. The two-tonne configuration provides a more realistic basis for the current capital recovery model. The one-tonne configuration requires separate pricing and operating-cost assumptions.

### Limitations and remaining risks

The principal uncertainties include Ethiopian installation costs, import expenses, customer willingness to pay, seasonal utilisation, maintenance availability and competitor warranty conditions. The six-day monitoring interval also limits conclusions about long-term market developments.

### AI use and responsibility

ChatGPT supported competitor research, price benchmarking, financial calculations, research documentation, academic wording and GitHub workflow preparation. The three research runs were manually initiated. GitHub Actions was tested separately, but automated AI research remained inactive because an API key was not configured.

Final responsibility for source verification, interpretation and marketing decisions remains with the student.
## Original research prompts

### Run 1

```text
Context: I am preparing an international marketing report for EthioFresh,
a proposed exporter of small solar-powered cold rooms (1-2 tonne) from China
to the Meki-Batu horticultural corridor in Ethiopia. The uploaded report is
my proposal draft; treat it as the source of truth for my product, market
and positioning.

Competitor list: the competitor list and known facts are in Chapter 4.2
(Competitor and substitute analysis) of the uploaded report. My direct
competitors: InspiraFarms (with Ethiopian partner MEETA, announced March 2025),
Siram PLC, Rinnah Thermal. The GIZ solar cold storage pilot (2023) is a
donor-funded precedent, not a commercial competitor.

Important: the Siram PLC and Rinnah Thermal entries in Chapter 4.2 are
unverified leads. Confirm or refute them with sources before adding
anything else.

Always answer in a structured table, always give source URLs, always mark
unverifiable claims as "unverified" instead of guessing.
```

### Run 2

```text
Run 2. Based on Run 1 (attached), do three things:
1. Price evidence: find any published or reported price for solar cold rooms or
   walk-in cold rooms in East Africa (USD), including InspiraFarms and GIZ-funded
   units, to benchmark my USD 25,000 installed-price assumption.
2. New entrants: search for any new solar cooling supplier active in Ethiopia
   in 2025-2026 that was not in my list.
3. Gap check: which of my Chapter 4.2 competitor-table cells (capacity, installed
   cost, local support) still lack evidence, and what exact search would find it?
```

### Run 3

```text
Run 3 - change check. Compare competitors.md and my Run 1/Run 2 tables against
the current web. List: new findings, changed findings, removed findings. If
nothing changed, say so explicitly - a documented "no change" result is still
evidence of monitoring.
```
