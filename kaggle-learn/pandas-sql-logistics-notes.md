# Kaggle Learn — Pandas & SQL for Logistics & Customs (Quick Reference)

## 1. Pandas Essentials for Inventory & Packing Lists
- **Load & Inspect:** `df = pd.read_csv("packing_list.csv")`; `df.info()`, `df.isna().sum()`.
- **Hygiene Checks:** Filter invalid HS codes (`~df["hs_code"].astype(str).str.match(r"^\d{6,10}$")`) and non-positive weights/dimensions.
- **GroupBy & Aggregations:** `df.groupby("hs_code")[["boxes", "gross_weight_kg"]].sum()`.
- **Three-Way Matching:** `pd.merge(po_df, receipt_df, on="po_number", how="outer", indicator=True)`.

## 2. SQL Essentials for Supply Chain KPIs
- **Delayed Shipments:** `SELECT shipment_id, port_of_discharge, DATEDIFF(day, eta, ata) AS delay_days FROM shipments WHERE ata > eta;`
- **Top Suppliers by Spend:** `SELECT supplier_id, SUM(amount_eur) AS total_spend FROM purchase_orders GROUP BY supplier_id ORDER BY total_spend DESC LIMIT 10;`
- **Demurrage Exposure:** `SELECT container_no, GREATEST(0, gate_out_day - free_days) * daily_rate_eur AS demurrage_eur FROM containers;`
