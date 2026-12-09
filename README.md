# HAVI Supply Chain Data Visualization Competition

**First-place team project · Third OMIS Department Data Visualization Competition · Northern Illinois University**

A supply chain analytics case study examining the flow of ingredients from suppliers through distribution centers to quick service restaurants. The deliverables translate operational data into an executive dashboard and a five-minute presentation focused on inventory alignment, supplier reconciliation, and excess delivery.

## Start with the deliverables

- [Dashboard export](HaviDataVizCompDashBoards.pdf): the visual presentation of findings.
- [Presentation notes](havi.txt): the business questions, calculations, and recommendations.
- [Analysis tables](Havi%20comp%20new%20data%20sets/): inventory gaps, supplier performance, and waste-analysis extracts.

## Business questions and approach

| Question | Analysis | Decision supported |
| --- | --- | --- |
| Are restaurants receiving the right quantities? | Compare receipts with expected ingredient usage derived from sales and recipes | Identify over-delivery and improve replenishment alignment |
| Do supplier shipments reconcile with DC receipts? | Compare quantities across supply chain stages | Investigate reporting or timing discrepancies |
| Where does excess supply concentrate? | Summarize overages by restaurant and product | Prioritize waste-reduction opportunities |

The project uses Python/pandas for analytical preparation and Power BI for dashboarding and executive storytelling.

## Findings

The existing project write-up reports no understocking under its expected-usage calculation, alongside recurring excess delivery. Some supplier-to-DC comparisons show negative shipment gaps, where recorded receipts exceed reported shipments.

These are signals for investigation. Recipe-based expected consumption and receipt differences do not, by themselves, measure realized food waste or establish the cause of a reconciliation gap.

## What this work demonstrates

Connecting datasets across multiple supply chain stages, defining operational KPIs, checking apparently contradictory records, and turning analysis into a clear business recommendation.

## Scope and reproducibility

This repository preserves the dashboard export, presentation material, and derived analytical tables. It does not include a complete executable transformation pipeline or a native Power BI report file. Findings describe the competition analysis; no realized operating-cost savings are claimed.
