# Live NSE Equity DCF & Trading Comps Valuation Engine (TCS.NS)

An institutional-grade automated equity valuation pipeline built in **Python** and **Excel** to value **Tata Consultancy Services Ltd (NSE: TCS)** against Tier-1 Indian IT Services peers (**Infosys, Wipro, HCLTech, Tech Mahindra**).

![Valuation Football Field](output/TCS_Football_Field.png)

## Key Valuation Findings
* **Current Market Price (CMP):** ₹2,522.30 | **Market Cap:** ₹9.13 Lakh Cr
* **WACC (Discount Rate):** **11.40%** *(anchored to 6.80% India 10Y G-Sec yield, 5.50% India ERP, and a normalized 0.85 IT sector beta)*
* **DCF Intrinsic Value (Base Case):** **₹2,468.05** *(-2.2% vs. CMP; 5-Year FCFF forecast FY27E–FY31E with 4.5% terminal growth)*
* **Trading Comps Implied Range:**
  * **Peer Trailing P/E (18.1x):** ₹2,603.69
  * **Peer Forward P/E (16.0x):** ₹2,564.07
  * **Peer EV/EBITDA (12.8x):** ₹2,663.29

## Technical Highlights & Financial Engineering
1. **Live NSE Data Ingestion (`1_fetch_data.ipynb`):** Pulls real-time share prices, market cap, debt, cash, and 4 years of historical financial statements (`FY23A–FY26A`) via `yfinance`.
2. **Data Anomaly Detection & Cleaning (`2_dcf_and_comps_model.ipynb`):**
   * Overrode noisy raw API beta (`0.075`) with a normalized large-cap Indian IT sector beta (`0.85`).
   * Filtered out USD/INR reporting currency mismatches in third-party EV/EBITDA multiples for peer companies before computing peer medians.
3. **Dynamic Formula-Driven Excel Model (`3_export_excel_model.ipynb`):**
   * Exports a 3-tab workbook (`Executive_Summary`, `DCF_Model`, `Trading_Comps`) following Investment Banking color-coding conventions (**Blue** = Hardcoded Inputs, **Black** = Formulas, **Green** = Cross-Sheet Links).
   * Includes a live **2D WACC vs. Terminal Growth Sensitivity Matrix** using native Excel `=NPV()` formulas and an embedded floating-bar **Football Field Chart**.

## Repository Structure
```text
NSE_Equity_DCF_Comps_Engine/
├── data/                  # Extracted & cleaned NSE financial datasets (CSV)
├── scripts/
│   ├── 1_fetch_data.ipynb
│   ├── 2_dcf_and_comps_model.ipynb
│   └── 3_export_excel_model.ipynb
├── output/
│   ├── TCS_DCF_and_Comps_Model.xlsx
│   └── TCS_Football_Field.png
└── README.md
```