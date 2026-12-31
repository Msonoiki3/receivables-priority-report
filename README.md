# Receivables Priority Report (Power BI)

A guided practice project using made-up data. It answers one question:

**Which customer should be contacted first about unpaid invoices?**

![Power BI report showing total unpaid, unpaid amount by customer and priority score by customer](report.png)

## Answer

**Baker Foods.** Cooper Homes owes more in total, but Baker Foods has the highest priority score once lateness is counted.

## Data

- 15 made-up invoices from 5 fictional customers, all assumed unpaid as of 31 December 2026
- Columns: Invoice No, Customer, Invoice Date, Due Date, Amount, Days Overdue
- File: [practice_invoices.csv](practice_invoices.csv)
- All 15 rows were used and none were left out

## What I did

1. Loaded the data into Power BI and checked the headings, dates and number types in Power Query.
2. Built a card for the total unpaid, a bar chart by customer and a customer filter.
3. Added a calculated column in DAX, Power BI's formula language:

   ```
   Priority Score = Sheet1[Amount] * Sheet1[Days Overdue]
   ```

4. Compared customers by amount owed and by priority score.

## Results

| Customer | Total unpaid | Priority score |
|---|---:|---:|
| Baker Foods | 6,110 | 385,500 |
| Cooper Homes | 8,400 | 363,600 |
| Adams Supplies | 4,350 | 229,200 |
| Dixon Motors | 5,300 | 129,750 |
| Evans Printing | 3,180 | 69,000 |
| **Total** | **27,340** | **1,177,050** |

## Findings

1. **Contact Baker Foods first.** It owes less than Cooper Homes (6,110 against 8,400) but has a higher priority score (385,500 against 363,600).
2. **Two customers hold over half the money.** Cooper Homes and Baker Foods owe 14,510 of the 27,340 unpaid, about 53 out of every 100.
3. **About a quarter is very late.** Three invoices are more than 60 days overdue. They total 6,700, about 25 out of every 100.

## Recommendation

Contact Baker Foods first, then Cooper Homes. Review any invoice as soon as it passes 60 days overdue.

## Limits

- The data is made up, so the results do not describe any real business.
- The score treats a small, very late invoice the same as a large, slightly late one if the multiplied totals match. Amount and days overdue should also be read separately.
- The data does not include product type, payment history or agreed payment terms, which could change who to contact first.

## Tools

Power BI (online), Power Query, DAX, Excel
