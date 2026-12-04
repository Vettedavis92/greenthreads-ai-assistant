# GreenThreads AI Assistant — Business Testing Results

**Author:** Anchervette Davis
**Department:** Operations & Supply Chain
**Testing platform:** ChatGPT Edu Projects

## Testing Objective

The purpose of testing was to determine whether the AI assistant could perform realistic Operations and Supply Chain tasks using the uploaded GreenThreads knowledge files.

Five business tests were conducted in separate project conversations.

## Test 1 — Denver Opening Inventory Risks

### Prompt

Using only the uploaded GreenThreads knowledge files, identify the greatest inventory and supply chain risks for the Denver Store #13 opening. Identify the products and suppliers involved, explain why they are at risk, provide supporting numbers and sources, and recommend actions that the existing Operations and Supply Chain team can take without hiring additional corporate employees.

### Results

- Identified Bamboo Joggers and Active Shorts as the highest-risk products.
- Identified Song Hong Apparel and Mekong Textile Co. as priority suppliers.
- Reported $54,900 in Vietnam inventory exposure.
- Recommended AI-assisted shipment exception monitoring.
- Required human verification before operational decisions.

### Evaluation

Passed initial review. The response was informative but longer than necessary. Detailed shipment statistics require independent verification.

## Test 2 — Supplier Shipment Delays

### Prompt

Using only the GT_Ops_Inbound_Shipments dataset, analyze the historical delivery performance of Song Hong Apparel and Mekong Textile Co. for Bamboo Joggers and Active Shorts. Calculate the number of completed shipments, number of late shipments, percentage of late shipments, average days late, and maximum delay for each product. Exclude in-transit shipments. Show your calculations and supporting purchase order numbers. Do not invent missing information. Present the results in a concise comparison table.

### Reported Results

| Metric | Bamboo Joggers | Active Shorts |
|---|---:|---:|
| Completed shipments | 12 | 7 |
| Late shipments | 12 | 7 |
| Late delivery rate | 100% | 100% |
| Total days late | 145 | 49 |
| Average days late | 12.08 | 7.00 |
| Maximum delay | 19 days | 12 days |

### Evaluation

Passed arithmetic review. The assistant provided supporting purchase order numbers and excluded in-transit shipments. Independent verification against the complete original dataset remains necessary.

## Test 3 — Inventory Costs

### Prompt

Using only the GT_SKU_Catalog and GreenThreads Case Brief, identify the four products included in the Denver Store #13 opening. Provide each product's supplier, opening quantity, unit cost, total inventory cost, and lead time. Calculate the total opening inventory cost and the percentage of the inventory budget allocated to Vietnam-based suppliers. Show your calculations, cite your sources, and exclude products that are not part of the Denver launch. Do not invent missing information.

### Results

| Product | Quantity | Unit Cost | Total Cost |
|---|---:|---:|---:|
| Classic Tee | 1,600 | $14.25 | $22,800 |
| Active Shorts | 1,200 | $22.00 | $26,400 |
| Bamboo Joggers | 950 | $30.00 | $28,500 |
| EcoFleece Hoodie | 850 | $38.00 | $32,300 |
| Total | 4,600 | | $110,000 |

Vietnam inventory exposure:

$26,400 + $28,500 = $54,900

$54,900 / $110,000 x 100 = 49.91%

### Evaluation

Passed calculation review. The assistant correctly excluded non-launch products and distinguished inventory costs from the overall store opening budget.

## Test 4 — Portland Store Data Analysis

### Prompt

Using only the GT_Portland_Store_Daily_s10.csv dataset, analyze daily store performance. Identify the dates covered, calculate total and average daily foot traffic and transactions, identify the highest and lowest traffic days, and explain any unusual patterns. Show your calculations and supporting data. Explain how these findings could help the Operations and Supply Chain team plan inventory. Do not invent missing information or assume that Portland's performance guarantees Denver's future performance.

### Reported Results

| Metric | Result |
|---|---|
| Analysis period | July 6–25, 2026 |
| Days analyzed | 20 |
| Total foot traffic | 8,282 |
| Average daily traffic | 414.1 |
| Total transactions | 976 |
| Average daily transactions | 48.8 |
| Total units sold | 1,676 |
| Highest traffic day | July 18 |
| Highest daily traffic | 1,932 |
| Lowest traffic day | July 7 |
| Missing returns value | July 9 |

The assistant identified an unusual promotional traffic spike and recommended separating promotional demand from regular demand.

### Evaluation

The assistant recognized missing information and avoided treating Portland's performance as a guaranteed forecast for Denver. Reported totals and individual records should be independently reconciled against the original CSV before operational use.

## Test 5 — Management Recommendations

### Prompt

Act as the GreenThreads Operations and Supply Chain AI Assistant. Using the uploaded knowledge files, create a concise management action plan to support the Denver Store #13 opening within 90 days without hiring additional corporate employees. Identify the three highest-priority actions, supporting evidence, responsible employees or departments, recommended timelines, and measurable performance indicators. Explain where human approval is required. Do not invent costs, savings, staffing information, or supplier commitments. Keep the response under 400 words.

### Results

The assistant identified three priorities:

1. Secure opening inventory, prioritizing Bamboo Joggers and Active Shorts.
2. Implement AI-assisted shipment exception monitoring.
3. Protect contingency funding and verify opening readiness.

The assistant provided proposed timelines, responsible departments, and measurable performance indicators.

### Evaluation

Passed initial review. The assistant distinguished proposed targets from confirmed commitments and required human approval. Proposed departmental responsibilities require management confirmation.

## Overall Testing Summary

| Test | Evaluation |
|---|---|
| Inventory risks | Passed initial review |
| Supplier shipment delays | Passed arithmetic review |
| Inventory costs | Passed calculation review |
| Portland store data | Completed; source reconciliation required |
| Management recommendations | Passed initial review |

## Conclusion

The assistant demonstrated its ability to organize business information, identify operational risks, calculate inventory costs, and provide actionable recommendations.

Testing also demonstrated the importance of concise responses, independent source verification, accurate calculations, and human oversight.

The assistant should support existing employees rather than replace their decision-making authority. Actual productivity improvements and financial benefits must be measured before making claims about savings or return on investment.
