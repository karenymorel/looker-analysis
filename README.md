## Data Analysis & Business Intelligence (Looker Studio)

As part of this End-to-End data pipeline, an interactive Dashboard was developed and connected in real-time to a PostgreSQL database of a Tool management app to monitor logistic flow and maintenance costs.

**[View Interactive Dashboard in Looker Studio](https://datastudio.google.com/s/oVWycPPgnqU)**

> **Privacy and Architecture Note:** *To protect operational confidentiality and comply with security regulations, this dashboard is powered by programmatically generated synthetic data. The objective of the project is to demonstrate the pipeline's architecture and the ability to extract insights in a simulated environment.*

### Business Insights & Conclusions

Based on the exploration of the operational and financial data (pages 1 and 2), the following strategic opportunities were identified:

## 1. Applying the Pareto Principle to Costs (Focus on Power Tools)
* **Finding:** Expense analysis reveals an extreme concentration of costs. Out of the $81,126 USD invested in repairs, a large portion of the budget is consumed by just three tools: Electric Drills (~$40k), Angle Grinders (~$21k), and Circular Saws (~$17k), all of which are motorized. Manual tools represent a marginal expense.
* **Recommendation:** It is recommended to seek warranties and spare parts negotiations with power equipment suppliers. Additionally, it is suggested to train the crew of 20 operators on the specific use of drills and grinders, as improper handling is what is driving this high volume of repairs.

## 2. Workshop Structure Audit (In-house vs. Outsourced)
* **Finding:** Heavy maintenance spending is divided almost evenly between third-party External Workshops (52.9%) and the In-house Workshop (47.1%), maintaining an average cost of $122 USD per repair.
* **Recommendation:** It is suggested to perform an analysis of structural fixed costs. If repairing heavy equipment in-house costs almost the same as outsourcing it, we could save the expense of maintaining our own physical space, bench tools, and mechanics. Outsourcing 100% of these services could increase the company's liquidity.

## 3. Warehouse Optimization
* **Finding:** An extreme operational concentration was detected in Compartment A, which incorporates around 1,200 operations (double that of Warehouse B or Field Work).
* **Recommendation:** This imbalance indicates a clear bottleneck in the main warehouse, where many tools are temporarily stored in high-traffic zones. To avoid delays during operator shift changes, it is recommended to redistribute high-rotation tools to Warehouse B. This will balance the dispatchers' workload and speed up material delivery.
