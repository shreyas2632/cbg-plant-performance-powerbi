# CBG Plant Performance: what breakdowns really cost

![Power BI](https://img.shields.io/badge/Power%20BI-report-F2C811?logo=powerbi&logoColor=black)
![Data](https://img.shields.io/badge/data-synthetic-2E7D32)
![Period](https://img.shields.io/badge/period-Jan–Dec%202025-555)

A maintenance bill only shows what you paid to fix the machine. It leaves out the gas you didn't make while the machine was down.

This Power BI report puts both numbers side by side for a compressed biogas (CBG) plant. It combines daily production (MIS), hourly equipment sensor readings (SCADA) and SAP-style maintenance orders into one model. It then ranks every asset by what its failures actually cost the business.

> **About the data:** everything in this repo is synthetic. The plant, equipment, SAP notification numbers and costs were generated to behave like a real CBG plant. They are not exported from any company. Use them for learning and portfolio work only.

![Maintenance Financial Intelligence page: assets ranked by total failure cost](images/04-financial-intelligence.png)

---

## The short version

| | Full year 2025 |
|---|---|
| CBG produced vs target | **6,124 t** vs 6,570 t (**93.2%**) |
| Plant availability | **86.7%** |
| Unplanned downtime | **1,049 hours**, about 44 days |
| Breakdown repair spend (PM02) | **₹2.93M** |
| Production margin lost to breakdowns | **₹1.55M** |
| True cost of breakdowns | **≈ ₹4.5M**, about 53% more than the repair bill |
| Preventive spend (PM01) | **₹0.26M**, about 8% of maintenance spend |

## What the data says

**1. A third of the true cost never reaches the ledger.**
For every ₹1 spent fixing a breakdown, another ₹0.53 was lost in production. That loss never appears in the maintenance budget, because it shows up as lower output, not as a cost line.

**2. Breakdowns are expensive. Preventive work isn't.**
Low-lubrication breakdowns cost ₹272.9K to repair and another ₹164.7K in lost margin over the year, ₹437.6K in total. All the preventive lubrication jobs together cost ₹44.2K to carry out and lost only ₹1.2K of production while they ran. The same gap appears for every failure mode: each breakdown type loses between ₹84K and ₹208K in margin, while each type of preventive task loses about ₹1K.

**3. The top failure modes all give warning signs first.**
Misalignment (₹208K lost), overheating (₹180K) and blockage (₹167K) lead the list, followed closely by low lubrication, seal leakage and sensor faults. Vibration and temperature usually drift before these failures, and the SCADA data already records both.

**4. Criticality class doesn't match financial impact.**
Five assets account for 34% of all breakdown cost. The second most expensive is the Line B trommel feed conveyor, which is rated criticality **C**. If maintenance is prioritised only by criticality class, this asset gets less attention than its cost justifies. The report ranks assets by money instead.

## Report pages

| Page | Question it answers |
|---|---|
| **Executive Performance** | Are we hitting target? How available is the plant, and where are the repair hours going? |
| **Equipment Reliability** | Which assets fail most often, and what fails on them? |
| **Maintenance and Cost** | Where does the maintenance money go: labour, spares or contractors? Preventive or corrective? |
| **Maintenance Financial Intelligence** | What does each asset's failure *really* cost? What should we do first: P1 act now, P2 plan, or P3 monitor? |

| Executive Performance | Equipment Reliability |
|---|---|
| ![Executive Performance page](images/01-executive-performance.png) | ![Equipment Reliability page](images/02-equipment-reliability.png) |
| **Maintenance and Cost** | **Maintenance Financial Intelligence** |
| ![Maintenance and Cost page](images/03-maintenance-and-cost.png) | ![Maintenance Financial Intelligence page](images/04-financial-intelligence.png) |

## How it's built

```mermaid
flowchart LR
    A[Plant MIS 2025.xlsx<br/>daily production] --> PQ[Power Query<br/>clean + type + rename]
    B[Plant SCADA 2025.xlsx<br/>hourly sensors, 175K rows] --> PQ
    C[Plant Maintenance 2025.xlsx<br/>SAP PM notifications, orders, failures] --> PQ
    PQ --> M[(Star schema<br/>Equipment Master + Calendar)]
    M --> D[DAX measures]
    D --> R[4-page Power BI report]
```

### Data model

| Table | Source | One row per |
|---|---|---|
| `Daily_MIS` | Plant MIS 2025 | day: feed, biogas, methane %, CBG produced, target, downtime, availability |
| `SCADA Hourly` | Plant SCADA 2025 | equipment per hour: bearing/winding/oil temperature, vibration (RMS, axial, radial), current, load, failure flags |
| `PM Notifications` | Plant Maintenance 2025 | SAP-style maintenance notification |
| `Work Orders` | Plant Maintenance 2025 | PM01 preventive or PM02 corrective order, with labour, spares, contractor and production-loss cost |
| `Failure Events` | Plant Maintenance 2025 | breakdown, linked to its notification and work order |
| `Equipment Master` | all three files | asset: 20 assets with process area, discipline and criticality A/B/C |
| `Calendar`, `Failure Modes`, `Order Types`, `Key Measures` | built in Power BI | dimension tables and the DAX measure table |

### How the money is calculated

```
Direct spend        = Labour cost + Spare part cost + Contractor cost
Margin lost         = Production loss units × Contribution margin per unit
Total failure cost  = Direct spend + Margin lost
Loss-to-repair      = Margin lost ÷ Direct spend
```

## Open it yourself

1. Download [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Open `report/CBG Plant Performance Report.pbix`.
3. To refresh it from the source files, go to **Transform data → Data source settings** and point each source to the matching file in `data/`.

No Windows? `report/CBG Plant Performance Report.pdf` shows the report pages.

```
├── report/        .pbix file and PDF export
├── data/          the three synthetic source workbooks
└── images/        page images used above
```

## Limitations

- **The data is synthetic.** January–June was generated first, and July–December was generated later to continue the same patterns. Lost margin per rupee of repair falls from about 0.7 in H1 to about 0.3 in H2. That drop comes from how the data was generated, not from a real improvement, so I don't read it as one.
- **Refresh is manual.** The report reads Excel files. In a real plant, SCADA would come from a historian and maintenance orders from SAP PM, on a scheduled refresh.
- **Margin lost is an estimate.** It assumes every lost unit would have been sold at the standard contribution margin.

## What I'd add next

- An early-warning page that flags assets whose vibration or temperature trend looks like it did before a past failure. The `Failure Within Next 24h` label in the SCADA data is already set up for this.
- A preventive-vs-corrective scenario: if PM spend doubled on the top five assets, how much breakdown cost would it need to prevent to pay for itself?

## About me

I'm **Shreyas Patil**, a mechanical engineer doing an MSc in Business Analytics at Dublin City University. Before the MSc I ran operations and reporting across six biogas/RNG plants. This project is my attempt at the report I always wanted back then.

If you work in plant operations or reliability, I'd like to hear how your site counts the cost of downtime. Open an issue or reach me on [LinkedIn](https://www.linkedin.com/in/shreyas-patil-694097225/).
