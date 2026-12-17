# Global Health Supply Chain Dashboard (Excel)

An interactive Excel dashboard built on the USAID Supply Chain Shipment Pricing Data (HIV/ARV and lab commodity shipments, 2006 to September 2015). Built with Power Query, the Excel Data Model (Power Pivot), DAX measures, PivotCharts and slicers.

![Dashboard screenshot](dashboard-screenshot.png)

**File:** [`Excel_Dashboard.xlsx`](Excel_Dashboard.xlsx). Open it in Excel for Windows to use the slicers (the data is stored inside the file's Data Model).

## Questions the dashboard answers
| Area | Question | Visual |
|---|---|---|
| Delivery | What share of line items arrived on or before the scheduled date, and how has it changed? | On-time % by year (line chart) |
| Spend | Which countries receive the most shipment value? | Top 10 countries (bar chart) |
| Products | Which product groups account for the spend? | Value by product group (column chart) |
| Vendors | Which suppliers ship the most, and how reliable are they? | Top 10 vendors (bar chart) |

Slicers for Country, Product Group and Shipment Mode filter every chart and KPI card.

## Headline findings (full dataset, no filters)
- 10,324 line items, about $1.63B total shipment value, 88.5% delivered on time.
- On-time delivery fell from about 96% in 2009 to about 76% in 2011, then recovered to about 92% in 2012. The data shows the drop but not its cause.
- Spend is concentrated: the top 5 countries (Nigeria, Zambia, Mozambique, Tanzania, Cote d'Ivoire) account for about 63% of value, and ARV medicines for about 87%.
- The largest "vendor", SCMS from RDC (67% of value), is the program's own regional distribution center, so it is excluded from the vendor chart.

## Method
1. **Power Query:** imported the CSV (Windows-1252 encoding), typed the date columns, added `Days Late` (delivered minus scheduled date), converted freight and weight to numbers (text such as "Freight Included in Commodity Cost" became null), and labeled missing Shipment Mode as "Not recorded".
2. **Data Model:** loaded the cleaned table plus a Calendar date table related to Scheduled Delivery Date.
3. **DAX measures:**
```
Line Items:=COUNTROWS(shipments)
Total Value:=SUM(shipments[Line Item Value])
Total Quantity:=SUM(shipments[Line Item Quantity])
On-Time %:=DIVIDE(CALCULATE([Line Items], shipments[Days Late] <= 0), [Line Items])
Value % of Total:=DIVIDE([Total Value], CALCULATE([Total Value], ALL(shipments[Country])))
Vendor Value:=CALCULATE([Total Value], KEEPFILTERS(shipments[Vendor] <> "SCMS from RDC"))
```
4. **Dashboard:** PivotCharts, KPI cards and slicers connected to every PivotTable through Report Connections.

## Caveats
- Each row is a line item, not a whole shipment.
- 2015 is a partial year (the file is dated 29 September 2015).
- The dataset's own notes say conclusions about lead times and freight cost by product or country will not be accurate, so delivery and freight results are shown at a high level only.
- About 40% of freight values are text rather than numbers and are treated as missing.

## Source
USAID Supply Chain Shipment Pricing Data, via Kaggle: https://www.kaggle.com/datasets/apoorvwatsky/supply-chain-shipment-pricing-data
