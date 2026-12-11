# EOQ Inventory Model

A Python model that calculates Economic Order Quantity, total annual inventory cost, safety stock and reorder points for 20 high-value SKUs, using real purchase prices from a beverage distributor dataset.

*Completed as an assigned analysis task during my volunteer Supply Chain Analyst role at Community Dreams Foundation (Oct 2025 – Oct 2026).*

Part of my supply chain analytics portfolio. It uses the same distributor data family as my [vendor performance warehouse](https://github.com/DhanushRathnashekar/vendor-performance-warehouse).

> **Read this first: demand is assumed.** Unit costs are real, but annual demand (500 units per SKU), ordering cost, lead time and demand variability are illustrative assumptions. The model shows the method, not a recommendation for these products. Replacing the assumptions with real per-SKU demand is the next step (see below).

![EOQ charts](EOQ_Analysis_Charts.png)

## Method

| Formula | Meaning |
| --- | --- |
| EOQ = √(2DS / H) | Order quantity that minimises ordering + holding cost |
| TC = (D/Q)·S + (Q/2)·H | Total annual inventory cost at that quantity |
| SS = z · σ_daily · √L | Safety stock for the target service level |
| ROP = d̄ · L + SS | Reorder point |

## Assumptions

| Input | Value | Basis |
| --- | --- | --- |
| Annual demand (D) | 500 units per SKU | Illustrative, same for every SKU |
| Ordering cost (S) | $50 per order | Midpoint of the $25–$75 range in supply chain texts |
| Holding rate | 20% of unit cost per year | Low end of the usual 20–30% range |
| Lead time (L) | 7 days | Illustrative weekly cycle |
| Service level | 95% (z = 1.645) | Common retail and distribution target |
| Daily demand std dev (σ) | 2 units | Illustrative |

## Results

- 20 SKUs selected by highest purchase price from 12,261 products (2017 purchase price list).
- Total annual inventory cost across the 20 SKUs: $104,558. Average EOQ: 10.4 units.
- EOQ falls as unit cost rises: the $11,111 Glen Grant 50 Yr Scotch has an EOQ of 4.7 units, because holding an expensive bottle costs more than placing another order.
- Safety stock (8.7 units) and reorder point (18.3 units) are the same for every SKU, which is a direct result of the uniform demand assumption. This is why real per-SKU demand matters.

Full results are in `EOQ_Optimization_Results.csv`. 

## Next steps

- Replace assumed demand with per-SKU sales history (the warehouse sales table) and use measured vendor lead times instead of 7 days.
- Compare EOQ against the supplier minimums and case-pack multiples a buyer actually faces.

## How to run

1. Download `2017PurchasePricesDec.csv` from the Kaggle "Vendor Performance Analysis" dataset and put it next to the notebook.
2. Install pandas, numpy and matplotlib.
3. Run `EOQ_Inventory_Optimization.ipynb` top to bottom.

## Tools

Python (pandas, NumPy, matplotlib), Jupyter
