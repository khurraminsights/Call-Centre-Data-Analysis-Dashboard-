# Call Centre | Excel Service Performance Dashboard

**Microsoft Excel · PivotTables · Interactive charts · Source-data reconciliation**

An independent practice case study of 1,000 call records. I built a dashboard to review call volume, customer ratings and recorded purchase amounts, then checked that the reporting metrics reconcile to the workbook's source tables.

[Download the Excel workbook](./Call%20centre%20Project.xlsx) · [Dashboard preview](https://github.com/user-attachments/assets/f642e03e-1ceb-4ebd-bd9c-0f183eaf7cb4) · [Portfolio](https://khurraminsights.github.io/Portfolio-/)

## Business questions

- How does call volume vary by month, city, customer group and representative?
- How do total purchase amounts and average amount per call differ across groups?
- How should satisfaction ratings be counted consistently?

## Data and analytical approach

- **Period:** 1 January – 31 December 2023.
- **Scope:** 1,000 unique calls, 15 distinct customer IDs and five representatives (R01–R05).
- Checked the call-level table for unique call IDs and matched customer attributes by Customer ID.
- Used Excel PivotTables, charts and interactive filters to compare call volume, purchase amounts and ratings.
- Reconciled the underlying totals and examined how rating rounding changes the reported KPI.

## Reconciled results

| Metric | Value |
| --- | ---: |
| Unique calls | 1,000 |
| Distinct customers | 15 |
| Total recorded Purchase Amount | 96,623 |
| Average Purchase Amount per call | 96.62 |
| Mean recorded satisfaction (including one zero) | 3.89 / 5 |

The workbook labels the monetary field **Purchase Amount**; it does not establish a currency denomination or that this field represents recognized revenue.

| Customer gender recorded | Calls | Purchase Amount | Average amount per call |
| --- | ---: | ---: | ---: |
| Male | 401 | 38,835 | 96.85 |
| Female | 599 | 57,788 | 96.47 |
| Total | 1,000 | 96,623 | 96.62 |

Both group counts and purchase amounts reconcile to the overall totals. The averages are similar; the higher female-group total reflects its larger call count. These are descriptive results from the sample, not evidence of a causal demographic effect.

## KPI definition and quality check

The workbook displays a **5-star calls** KPI. The definition matters:

- **307** calls have a recorded rating that rounds to five.
- **29** calls have an original rating exactly equal to 5.0.
- One call has a recorded rating of zero. The saved ratings pivot covers the remaining 999 calls; the reported mean above includes the zero. Verify whether zero is a valid score or a missing-response code before redefining the denominator.

This distinction demonstrates why I check source values and calculation definitions before interpreting dashboard cards. A clearer KPI label would be *Ratings rounded to 5*; an exact-five KPI should count raw scores equal to 5.0 instead.

## Review and reproduce

1. Open the [original Excel workbook](./Call%20centre%20Project.xlsx) in Microsoft Excel.
2. Inspect the calls table at `Data!B3:L1003` and the customer table at `Data!Q3:T18`.
3. Count distinct call IDs, aggregate the Purchase Amount field and divide by the call count. Reconcile the amount with `Pivot!B4`.
4. Join customer attributes by customer ID and check that grouped calls and amounts sum to the overall control totals.
5. Compare the original satisfaction scores to the rounded representation in `Pivot!A94:B100`. Keep the denominator explicit.

## Scope and limitations

This is a portfolio practice workbook, not a verified operational engagement or evidence of paid contact-centre work. Call dates have day-level precision only; time-of-day performance, staffing requirements and service-level outcomes cannot be evaluated from this file. No intervention, revenue uplift or forecast is claimed. The original workbook is preserved; this documentation clarifies the reproducible metrics and KPI definitions rather than altering saved visuals.

**Khurram Naveed** · [LinkedIn](https://www.linkedin.com/in/khurram-naveed-0083851aa/) · [GitHub](https://github.com/khurraminsights)
