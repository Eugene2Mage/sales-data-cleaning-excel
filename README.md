# Sales Data Cleaning and Dashboard (Excel)

Cleaning a messy sales orders export in Excel, then building a PivotTable dashboard on top of it. The raw file had 627 rows; after cleaning, 570 unique orders worth $356,112 remain. Every change is recorded in a log, and every cleaning step was checked against an independent calculation in Python.

![Sales dashboard built in Excel](images/sales-dashboard.png)

## The problem

A sales export that arrives with duplicates, inconsistent spellings, dates in several formats, broken emails and phone numbers, and missing values cannot be trusted for totals or reports.

## Data

A practice dataset of sales orders: one row per order, 15 columns (order ID and date, customer name, email, phone, region, product and category, quantity, unit price, discount, total amount, payment method, sales rep, order status). The customer details are not real people.

## What was wrong, and what I did

| Area | Issue found | Action |
|---|---|---|
| Structure | 6 blank rows, 1 stray TOTAL row | Deleted |
| Duplicates | 50 repeated orders | Removed (570 unique orders left) |
| Dates | 543 dates in 7 formats; 27 impossible | Converted to real dates; impossible ones blanked; day/month order inferred from the pattern and flagged (72) |
| Emails | 76 with missing @, `,com`, `@@`, stray commas | Repaired; 9 with no domain blanked |
| Phones | 432 in 7 formats; 71 truncated to 6 digits | Standardised to `+254XXXXXXXXX`; truncated ones blanked |
| Quantity | 20 negative, 10 zero, 7 impossible (999, 1500), 13 written as words | Made positive, blanked, or converted to digits |
| Unit price | 136 with `$` or `USD`, 35 using a decimal comma, 8 negative, 4 outliers | Cleaned or blanked |
| Discount | 167 as `10%`, 24 as words, 29 as whole numbers, 17 impossible (150) | Converted to fractions or blanked |
| Total | 114 with currency symbols, 19 with thousands commas, 7 negative | Cleaned |
| Recovery | Missing values solvable from the order total | 24 quantities, 16 prices and 44 discounts recovered; 1 implausible price left blank |
| Reconciliation | Total should equal quantity x price x (1 - discount) | 404 verified, 29 filled, 38 flagged and left unchanged |

The full log is in `data/cleaning_log.csv`.

## Findings

- **Electronics drives the business:** $273,000, or 77% of sales. Laptops alone are $132,219 (37%).
- **October 2025 was the peak month** at $42,548.
- **Cancellations are the biggest leak:** 28% of orders with a status were cancelled or refunded (156 of 554).
- **South leads regions** with $107,481 (30%).
- **Discounts show no clear lift** in median order value.

Top performers: Laptop ($132,219), Evans Cheruiyot (reps, $77,621), PayPal (payment method, $106,625).

## Data quality caveats

- Only 301 of 570 rows have every field filled. Phone is the weakest (76% filled), then email (91%) and order date (95%).
- 38 orders have a total that does not match quantity x price x (1 - discount). I kept and flagged them rather than overwrite the recorded figure.
- The cancellation rate uses the 554 orders that have a status.
- Average order value ($634) uses only the 562 orders that have a total.

## Recommendations

1. Investigate cancellations first: check which products, reps and payment methods they cluster in.
2. Reduce reliance on Electronics, which is 77% of sales.
3. Review discounting, since there is no visible benefit in order value.
4. Fix data capture at the source: required fields and dropdowns for category and payment method.

## Files

```
report/     written report (Word)
workbook/   Excel-style workbook: Raw_data, clean, log and PivotTable sheets (.ods)
data/       clean_orders.csv (570 rows) and cleaning_log.csv
images/     dashboard screenshot used as the portfolio preview
```

Tools: Excel (cleaning, formulas, PivotTables), Python/pandas (independent checks of every step).
