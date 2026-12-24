# EthioFresh | Solar cold storage in Ethiopia

[Product website](https://liwen-lgtm.github.io/ETHIOFRESH/) · [Defense slides](EthioFresh_Defense.pdf) · [Financial model](EthioFresh_Financial_Analysis.xlsx) · [Research results](EthioFresh_Competitor_Monitor_Runs_1-3.pdf)

## Project introduction

EthioFresh proposes exporting 1–2 tonne solar cold rooms from China to the Meki-Batu horticultural corridor in Ethiopia. A cooperative or local operator would buy the room and charge growers for each day they store a crate of produce. Can the operator recover an assumed USD 25,000 installed price within five years?

The proposal recommends seeking quotations for a **two-tonne pilot**. At USD 0.60 per crate-day and USD 650 in monthly operating costs, a 100-crate room needs 59.3% average paid occupancy. A 50-crate room would need 118.5% under identical costs. The smaller option needs a separate quote. Local demand, usable capacity and installed prices remain **unverified**.

## Directory structure

| Path | Contents |
| --- | --- |
| [index.html](index.html) | Product website source |
| [EthioFresh_Defense.pdf](EthioFresh_Defense.pdf) | Defense presentation |
| [EthioFresh_Financial_Analysis.xlsx](EthioFresh_Financial_Analysis.xlsx) | Financial assumptions, occupancy tests and sales scenarios |
| [AI_Workflow.md](AI_Workflow.md) | Prompts, method and verification record |
| [EthioFresh_Competitor_Monitor_Runs_1-3.pdf](EthioFresh_Competitor_Monitor_Runs_1-3.pdf) | Competitor research across three runs |
| [.github/workflows/](.github/workflows/) | Separate GitHub Actions test |
| README.md | Project guide and evidence links |

## How to run and review

1. Open the [published site](https://liwen-lgtm.github.io/ETHIOFRESH/). To run it locally, choose **Code → Download ZIP**, extract the folder and open **index.html** in a browser.
2. Download the workbook and open a copy in Excel. Start with **Summary**. On **Recovery**, inspect C6 through C11 for price, fee, cost, days, recovery period and crate weight. Change C7 from 0.60 to 0.40. The two-tonne five-year occupancy requirement should rise from 59.3% to 88.9%. Restore 0.60 before testing other changes.
3. Review **Occupancy** for sensitivity, **Forecast** for conditional sales and **Market** for market assumptions. Simple payback excludes financing, taxes, discounting and major replacements.
4. To repeat the research, open the prompt log. Supply Chapter 4.2 of the proposal and the earlier results to a web-enabled AI tool. Run the prompts in order, check the underlying sources and record the observation date. Separate new events from older evidence discovered later. Mark unsupported findings **unverified**. The earlier change check used the proposal and prior tables because competitors.md was unavailable.

## Data sources

| Evidence | How the project uses it |
| --- | --- |
| [Siram](https://siramplc.com/services/refrigeration-systems) and [Rinnah](https://rinnah.net/projects/) | Cold-room service leads. Comparable solar installations in Meki-Batu remain unverified. |
| [InspiraFarms and MEETA](https://www.inspirafarms.com/empowering-ethiopia-with-advanced-cold-room-solutions/) | Ethiopian service partnership. Local response times remain unverified. |
| [GIZ case study](https://energypedia.info/images/a/ac/Increasing_Crop_Yields_in_Rural_Ethiopia_GBE_Case_Study_GIZ_2023.pdf) | Donor-funded solar cooling precedent, excluded from commercial price comparisons. |
| [Kenya cold-chain assessment, p. 26](https://efficiencyforaccess.org/wp-content/uploads/Assessment-of-the-Cold-Chain-Market-in-Kenya.pdf#page=26) | Historical FreshBox selling price of USD 11,480–12,300 for 2–4 tonnes. Ethiopian delivery, duty and installation costs remain unverified. |
| EthioFresh proposal, Table 4 and workbook | Illustrative costs, fees and capacity. The project has no measured pilot results. |

## AI usage statement

The student initiated three ChatGPT research runs. On 17 December 2026, Run 1 checked suppliers and Run 2 compared prices and evidence gaps. On 23 December, Run 3 found no material market change over six days. Two observation dates provide limited evidence about longer trends.

ChatGPT also assisted with drafting, editing, financial formulas, the README and defense materials. The exact research model versions are unverified. The student is responsible for checking sources, reviewing calculations and making the final recommendation. The separate GitHub Actions test reported a missing API key and produced no AI research. Reviewing these files requires no API key.
