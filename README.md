# RFM Segmentation on Online Retail Data

One notebook that scores retail customers on Recency, Frequency and Monetary value, turns the scores into segments, and charts the result with Plotly.

## Files

| File | What it is |
| --- | --- |
| `RMF.ipynb` | The notebook, 37 code cells, no markdown |
| `online_retail.csv.zip` | The dataset, zipped. It holds `online_retail.csv`, which is the filename the notebook opens, so unzip it into the same folder first |

## The data

541,909 invoice lines from 1 December 2010 to 9 December 2011, with the columns InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, CustomerID and Country. 135,080 rows have no CustomerID.

## What the notebook does

1. Loads the CSV, drops rows without a CustomerID, converts InvoiceDate to datetime, and adds TotalAmount as UnitPrice times Quantity.
2. Sets the reference date to one day after the last invoice in the data.
3. Groups by CustomerID into Recency (days since the last invoice), Frequency (a row count of invoices) and Value (sum of TotalAmount). Frequency counts rows, so a customer with several lines on one invoice counts more than once.
4. Scores R, F and M from 1 to 4 against the 25th, 50th and 75th percentiles, with the direction reversed for Recency so that recent customers score high.
5. Adds the three scores into RFM_Score and labels customers Low-Value (under 5), Mid-Value (5 to 8) and High-Value (9 and above). A second set of labels splits them again into VIP/Loyal, Potential Loyal, At Risk Customers, Can't Lose and Lost.
6. Charts: segment distribution as a bar chart, segment label against customer segment as a treemap, box plots of R, F and M for the VIP/Loyal group, a correlation heatmap of the three scores, and mean scores per segment.

Only `rfm_segment_distribution.html` is written to disk by the notebook. The other figures are displayed inline and not saved, and no chart output is committed here.

## How to run it

Python with pandas and plotly. Unzip the data, then run the cells from the top.
