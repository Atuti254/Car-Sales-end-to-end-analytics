# Car Sales Performance Dashboard

## 1. Project Objective
The objective of this project is to build an interactive Power BI Dashboard that analyzes car sales performance, revenue trends, profit margins, and operational delivery metrics. The dashboard provides a central view for stakeholders to evaluate top-performing car makes, monitor branch efficiency, and track customer satisfaction.

---

## 2. Data Import into Aiven
1. Created a cloud-hosted PostgreSQL database instance on Aiven.
2. Defined the database schema for the vehicle sales dataset.
3. Imported the CLEANED JSCARS dataset into the hosted PostgreSQL database instance.

---

## 3. Connecting Power BI to Aiven Database
1. Opened Power BI Desktop and selected Get Data > PostgreSQL database.
2. Entered the Aiven host server name, port number, and target database name.
3. Selected Import connectivity mode for fast visual rendering.
4. Authenticated using the database user credentials and SSL connection settings provided by Aiven.

---

## 4. Measures & Calculations Created (DAX)
The following DAX measures were calculated to populate the summary KPI cards:

* Gross Profit:
  `Gross Profit = SUM(Sales[Gross Profit])`

* Gross Profit Margin (%):
  `Gross Profit Margin % = DIVIDE(SUM(Sales[Gross Profit]), SUM(Sales[Revenue Recorded]), 0)`

* Total Orders:
  `Total Orders = COUNT(Sales[Order ID])`

* Average Delivery Days:
  `Average Delivery Days = AVERAGE(Sales[Delivery Days])`

* Average Rating:
  `Average Rating = AVERAGE(Sales[Customer Rating])`

---

## 5. Visuals Included in the Dashboard
* Executive KPI Cards: Header row displaying Gross Profit, Gross Profit Margin %, Total Orders, Average Delivery Days, and Average Customer Rating.
* Monthly Revenue Trend: Line chart tracking monthly revenue performance across the calendar year with enabled data labels.
* Brand Revenue Ranking: Horizontal bar chart ranking car makes by sales revenue (led by Toyota, Mitsubishi, and Mercedes Benz).
* Interactive Slicers: Customized tile slicers for Region and Branch enabling dynamic cross-filtering across all canvas visuals.

---

## 6. Key Insights
1. Top Revenue Brand: Toyota generates the highest total revenue among all manufacturers in the dataset.
2. Seasonal Spikes: Monthly revenue highlights clear sales peaks during mid-year months.
3. Operational Performance: Orders average ~19 delivery days while maintaining a 3.64 out of 5 customer rating.

---

## 7. Business Recommendations
1. Stock Management: Allocate extra inventory for high-demand manufacturers (like Toyota and Mitsubishi) prior to mid-year peak months.
2. Regional Targeting: Use the Region slicer to identify lower-performing branches and apply targeted promotional campaigns.
3. Logistics Optimization: Streamline fulfillment processes in regions with longer delivery times to improve customer satisfaction ratings.
