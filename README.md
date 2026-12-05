# amazon-logistics-delivery-optimization-SQL
SQL analysis of Amazon delivery logistics: data cleaning, delay analysis, route &amp; warehouse performance, agent ranking and shipment tracking KPIs using joins, CTEs, window functions and subqueries.
# Logistics Optimization for Delivery Routes – Amazon (SQL)

SQL-driven analysis of Amazon's delivery operations to find delays, inefficient routes, bottleneck warehouses and weak-performing agents.

## 📌 Business Problem
Delivery delays hurt customer satisfaction and increase operational cost. This project uses SQL to find the root causes of delays and suggest data-driven improvements.

## 🛠️ Tools & SQL Concepts
MySQL | Joins | Aggregations | Subqueries | CTEs | Window Functions (RANK, PARTITION BY) | CASE WHEN | Date Functions

## 🗂️ Dataset (5 tables)
| Table | Description |
|---|---|
| Orders | Order, warehouse, route, order/expected/actual delivery dates |
| Routes | Start/end location, distance, travel time, traffic delay |
| Warehouses | Processing time, dispatch time |
| Delivery Agents | Route, shift hours, avg speed, on-time % |
| Shipment Tracking | Checkpoints, checkpoint time, delay reason |

## 🔍 Analysis Performed
| Task | What I did |
|---|---|
| 1. Data Cleaning | Removed duplicate Order_IDs, filled NULL traffic delay with route average, standardized dates, flagged invalid delivery dates |
| 2. Delay Analysis | Delay per order, top 10 delayed routes, order ranking per warehouse using window functions |
| 3. Route Optimization | Avg delivery time, traffic delay, distance/time efficiency ratio, 3 worst routes, routes with >20% delayed shipments |
| 4. Warehouse Performance | Top 3 by processing time, total vs delayed shipments, bottleneck warehouses (CTE), on-time ranking |
| 5. Agent Performance | Agent ranking per route, agents below 80% on-time, top 5 vs bottom 5 speed (subqueries) |
| 6. Shipment Tracking | Last checkpoint per order, most common delay reasons, orders with >2 delayed checkpoints |
| 7. KPI Reporting | Avg delay per region, on-time delivery %, avg traffic delay per route |

## 🧮 Sample Query
```sql
WITH avg_processing AS (
    SELECT AVG(Processing_Time_Min) AS global_avg
    FROM warehouses
)
SELECT w.Warehouse_ID, w.Processing_Time_Min
FROM warehouses w, avg_processing a
WHERE w.Processing_Time_Min > a.global_avg;
```

## 📊 Key Findings
- (Apne results se yahan 3-4 points likho: sabse delayed route, bottleneck warehouse, top delay reason, on-time %)

## ✅ Recommendations
- (Apne PPT ke hisaab se: worst-efficiency routes ko re-plan karna, bottleneck warehouses ka processing time kam karna, <80% agents ko training, etc.)

## 🎥 Video Walkthrough
[Watch on Loom](https://www.loom.com/share/a9ceb5bb4ac14ea2974beb3468721639)

## 👩‍💻 Author
**Nisha Dongre** | [LinkedIn](https://linkedin.com/in/nisha-dongre-8b0a32255)
