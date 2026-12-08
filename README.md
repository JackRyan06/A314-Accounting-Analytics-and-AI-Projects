# A314 Accounting Analytics & AI Projects

Course projects from Indiana University’s Kelley School of Business.

## Module C · Fairview County Purchasing Card Audit

I built a Power BI report to help an internal auditor decide which purchasing card (P-card) transactions to review. This individual academic project uses simulated records for a fictional county. The analysis covers **12,638 transactions** across FY2020–FY2023.

**[View the audit dashboard (PDF)](https://github.com/JackRyan06/A314-Accounting-Analytics-and-AI-Projects/blob/Module-C---Auditing-P-Card-Transactions/Module%20C%20Lab%20PDF.pdf)** · [Power BI report and source CSVs](https://github.com/JackRyan06/A314-Accounting-Analytics-and-AI-Projects/tree/Module-C---Auditing-P-Card-Transactions)

### Findings

Four transaction-level tests produced **14 flags**. I documented **12 for follow-up** and cleared **two false positives** in the findings log. One cleared item was a lab purchase of isopropyl alcohol that matched the prohibited-purchase keyword search.

| Test | What I checked | Initial flags |
| --- | --- | ---: |
| Single-transaction limit | Individual charges above $5,000 | 4 charges |
| Potential split purchases | Multiple positive charges by the same cardholder at the same vendor on the same day that together exceeded $5,000 | 3 groups |
| Prohibited purchase screening | Keywords associated with restricted purchases in transaction descriptions or vendor names | 5 matches |
| Potential duplicate payments | Repeated positive charges with the same cardholder, vendor, date, and amount | 2 sets |

I also ran a **population-level Benford’s Law check**. The leading digit **2** appeared in **21.0%** of tested amounts versus **17.6%** expected, a difference of **3.4 percentage points**. I traced the concentration to purchases from Campus Tech Supply LLC and recorded it separately for follow-up. The transaction flags and digit deviation identify where to look for supporting evidence before drawing conclusions about control violations.

### How I built it

- **Power Query.** Combined four annual CSVs, standardized cardholder fields after finding different column headers in one year, and filtered the records to Fairview County. I reconciled the scoped row count before running the tests.
- **DAX and Power BI.** Built measures for exception counts and leading-digit frequencies. The dashboard shows exceptions by cardholder and includes a findings log with the disposition and rationale for each flag.

### Open the report

The PDF is the quickest way to review the dashboard. To refresh the `Module C Lab.pbix` file in Power BI Desktop, put the four CSVs in a dedicated folder and update the folder source under **Transform data → Data source settings**.
