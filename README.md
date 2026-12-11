# Project 5: Ghana vs Côte d'Ivoire Cocoa, 1961–2024

*Self-directed practice project using real public data from FAOSTAT.*

**Tools:** Excel 2021 for Mac (Power Query, XLOOKUP, dynamic arrays) · SQL (DB Browser for SQLite) · Tableau Desktop Public Edition

## 1. The question
How do Ghana and Côte d'Ivoire, the world's two biggest cocoa producers, compare on production, land used, yield (kg per hectare) and farm-gate prices from 1961 to 2024? And what can the data not tell us?

## 2. The data
Three CSV files downloaded from FAOSTAT (Food and Agriculture Organization of the United Nations, https://www.fao.org/faostat/) on 5 Dec 2026, licence CC BY 4.0:
- Ghana production, area harvested and yield (192 rows)
- Côte d'Ivoire production, area harvested and yield (192 rows)
- Producer prices in USD per tonne for both countries (46 rows)

Prices are missing for many years: Ghana only has 1991–2011, and Côte d'Ivoire has 1991–2011 and 2021–2024.

## 3. What I did
- **Excel Power Query:** appended the two country files (384 rows), pivoted them into one row per country per year (128 rows), merged the prices using a two-column key (country code + year) with a Left Outer join, and used a Left Anti join to list the 82 years with no price.
- **Excel formulas:** rebuilt the price lookup with XLOOKUP as a second method, then built a Summary (SUMIFS, MAXIFS, AVERAGEIFS), a decade table, a dashboard with three charts, and a one-page PDF.
- **SQL:** imported the cleaned tables and answered the same questions with GROUP BY, HAVING, INNER JOIN, LEFT JOIN with IS NULL, a subquery, CASE and UNION ALL.
- **Tableau:** related the production and price files on two fields, created a weighted-yield calculated field, and built a four-chart dashboard.

## 4. What I found
- In 2024 Côte d'Ivoire produced **1,890,442 tonnes**, **78.1%** of the two countries' combined total. Ghana produced 530,000 tonnes.
- Ghana's 2024 production was **49.4% below** its 2021 peak of 1,047,385 tonnes.
- Ghana's yield more than doubled, from 261.1 kg/ha in the 1960s to **556.1 kg/ha** in the 2020s. The 2020s are the first decade in which Ghana's yield is higher than Côte d'Ivoire's (505.0 kg/ha).
- Côte d'Ivoire grew mainly by farming more land: from 260,000 ha in 1961 to 3,814,984 ha in 2024.

**Recommendation:** compare the countries on yield, not only on tonnes, and fill the missing price years from another named source before doing any income analysis.

## 5. How I know it is right
- A Checks sheet with **19 reconciliation tests** (row counts, totals before and after each step, no duplicates, my yield matches FAO's yield, the Merge and XLOOKUP agree). All 19 pass.
- The same **12 key numbers** were calculated in Excel, SQL and Tableau, and all three tools agree.
- Refresh All re-runs every step from the raw files, and the checks still pass.

## 6. Limits
- 82 of 128 country-years have no producer price, so no value or income totals over the full period.
- About half of Ghana's figures and a third of Côte d'Ivoire's are FAO estimates or imputed values, not official numbers.
- Prices are in nominal US dollars and are not adjusted for inflation.

## Files
| File | What it is |
|---|---|
| P5_Cocoa_Yaw.xlsx | Main workbook: Power Query, Summary, Dashboard, Checks |
| P5_Cocoa_Dashboard.pdf | One-page Excel dashboard |
| P5_SQL_Queries.sql | All SQL queries (Q1–Q13) |
| P5_Cocoa_Tableau.twbx | Tableau dashboard |
| data/ | The three raw FAOSTAT CSVs |

*AI note: Claude wrote the step-by-step guide and expected answers. I built every file myself and checked each number against the Checks sheets.*
