# Courier-delivery-performance-analysis

An end-to-end data analytics workflow on an e-commerce fulfillment dataset to audit courier delivery performance and evaluate real-world supply chain scenarios.

## Tech Stack & Skills Demonstrated

- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
- **Data Engineering:** Exploratory Data Analysis (EDA), Data Cleaning & Standardization, Datetime Arithmetic (`pd.to_datetime`, `.dt` accessors), Reshaping (`pd.melt`).
- **Data Visualization:** Trend/Gap Analysis, Benchmark Bar Charts.

##  Key Insights & Methodology

1. **Data Cleaning:** Identified and reconciled structural naming anomalies (e.g., merging variations of `bluedart` and `blue dart`).
2. **SLA Verification:** Computed actual transit timelines against promised parameters to separate 'On-Time' shipments from 'Late' ones.
3. **Anomaly Identification:** Discovered and analyzed data pollution caused by ignoring the test order flag column, preventing artificially inflated performance metrics (specifically a +17% false inflation for ShipQuick).

##  Metric Definitions & Logic

* **Actual Transit Days:** The total number of days it took for the package to be delivered.:
  $$Actual\ Transit\ Days = Delivered\ At - Shipped\ At$$
* **Fulfillment Categorization:**
  How we decide if a courier did their job on time:
  ## On Time: If the package arrived on or before the promised day (Actual Transit Days   $\le$ Promised Days).
  ## Late: If the package arrived after the promised day.
* **On-Time Delivery Rate (KPI):** The core business metric calculated at the aggregate courier cohort level:
  $$On\text{-}Time\ Delivery\ Rate = \frac{\sum On\text{-}Time\ Orders}{\sum Eligible\ Orders}$$

##  Visualizations Included

## 1. Carrier Efficiency Benchmark
* **Chart Type:** Sorted Bar Plot (`sns.barplot`)
* **Objective:** Compares performance baselines across transit teams to guide smart carrier allocation.
* **Key Finding:** *Blue Dart* achieves the highest SLA efficiency rating ($67\%$), followed by *FastBee* ($50\%$), and *ShipQuick* trailing ($33\%$).

### 2. Actual vs. Promised Timeline Gap Analysis
* **Chart Type:** Dual-Line Plot with Point Markers (`sns.lineplot`)
* **Objective:** Tracks order-by-order variations across the time domain to flag specific delivery operational bottlenecks.
* **Key Finding:** Visually exposes structural breaches; any coordinate intersection where the solid *Actual Days* vector spikes above the *Promised Days* vector immediately spotlights an active SLA breach.
