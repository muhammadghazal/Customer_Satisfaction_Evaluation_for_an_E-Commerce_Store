# Customer_Satisfaction_Evaluation_for_an_E-Commerce_Store
An Excel workbook with 1,000 customer survey records, pre-built PivotTables, and a dashboard. Includes mean scores, % friction per area, top recurring feedback, and concise, actionable recommendations to improve product quality, customer service, and delivery.


# Customer Satisfaction Analysis — README

## Project summary
This Excel workbook contains a full customer satisfaction dataset, pre-built pivot analyses, and a dashboard-ready summary that support quick insight extraction and operational action. The materials are organized to let analysts and managers review raw responses, inspect aggregations, and act on the top recurring issues.

---

## Workbook structure
- Raw Data (Customer Survey Data)  
  - Row-level survey records with fields: **Customer ID**, **Survey Date**, **Product Quality (1–5)**, **Customer Service (1–5)**, **Delivery Experience (1–5)**, **Overall Satisfaction (1–5)**, **Likely to Recommend (Yes/No)**, **Feedback Comments**.  
  - Contains 1,000 observations (C-0001 … C-1000).

- Pivot Tables  
  - Aggregations by score for **Product Quality**, **Customer Service**, and **Delivery Experience** showing distribution percentages.  
  - Cross-tables for **Overall Satisfaction**, **Recommendation counts**, and frequency of **Feedback Comments**.

- Dashboard  
  - Concise summary of top findings and opportunities: the three most recurring feedback comments and suggested actions.  
  - Key summary metrics (mean scores and % friction) are available for quick review.

---

## Key metrics included
- Mean score per area: Product Quality (3.01), Customer Service (2.97), Delivery Experience (2.94), Overall Satisfaction (2.98).  
- % Rated 1 or 2 (friction) per area: Product Quality ~39.7%, Customer Service ~41.0%, Delivery Experience ~41.6%, Overall Satisfaction ~29.0%.  
- Top recurring feedback comments and counts (examples): “Product quality could be better”, “Had issues with customer support”, “Not happy with the purchase”.

---

## Main findings (high level)
- Product quality and customer service are primary drivers of dissatisfaction.  
- Delivery experience shows notable friction comparable to service.  
- A sizeable portion of respondents who answered “No” to recommending the service cite quality or support issues.  
- Comments include actionable signals (quality control, support training, post-purchase communication).

---

## Recommended next steps
1. Prioritize a root-cause review for items labeled “Product quality could be better” (inspect processes, suppliers, and QC thresholds).  
2. Launch a targeted customer support training and escalation streamlining program.  
3. Review post-purchase communication, returns, and expectations to reduce “Not happy with the purchase” cases.  
4. Use the workbook to track pre/post-intervention metrics (mean scores and % friction).

---

## How to use this file
- Open the workbook in Excel.  
- Review the **Raw Data** sheet to inspect individual responses and validate sample composition.  
- Use the **Pivot Tables** to filter by time ranges or other attributes (add slicers if needed).  
- Consult the **Dashboard** for a one-page executive summary and export it to PDF for reporting.

---

## Technical notes
- The data is structured for Excel analysis (PivotTables, PivotCharts, Conditional Formatting, slicers recommended).  
- If you plan automated refreshes, move raw data to a linked table or use Power Query to connect to the data source and enable scheduled refresh.  
- For advanced analytics (cohort analysis, sentiment classification of comments, or interactive reporting), migrating to Power BI or running Python/R scripts is recommended.

---

## Deliverables included
- Excel workbook: Raw dataset + pivot analyses + dashboard summary.  
- Actionable dashboard insights and recommended interventions are summarized in the Dashboard sheet.

If you want, I can: convert the dashboard to an interactive Power BI report, add slicers and dynamic filters in Excel, or prepare a concise PDF report summarizing the findings and recommended KPIs for monitoring.
