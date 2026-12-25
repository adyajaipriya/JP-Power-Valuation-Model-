# Jaiprakash Power Ventures Ltd. (JP Power) — Equity Valuation & Financial Model

A bottom-up financial model and valuation analysis of Jaiprakash Power Ventures Ltd. built in Microsoft Excel to evaluate post-turnaround fundamentals and intrinsic equity value.

## 📈 Key Valuation Outputs

- **Intrinsic Value (DCF Base Case):** ₹4.94 per share
- **Current Market Price (CMP):** ₹13.42 per share
- **Market Status:** DCF value is ~63% below CMP (CMP is ~2.7x the DCF value)
- **Weighted Average Cost of Capital (WACC):** 13.28%
- **Terminal Growth Rate:** 4.50%
- **Organic Expected Growth Rate:** -1.65%
- **Relative Valuation Range (EV/EBITDA & P/E):** ₹9.5 – ₹22.9 per share

---

## 🏢 Project Overview & Turnaround Context

Jaiprakash Power Ventures Ltd. presents a classic post-restructuring turnaround story in the Indian power sector. This model evaluates whether the market price reflects fundamental cash-flow performance after aggressive debt clean-up and operational stabilization.

---

## ⚙️ Core Modules & Methodology

### 1. Historical Financial Statements (FY17 – FY26)
- Integrated Income Statement, Balance Sheet, and Cash Flow Statement with dynamic reconciliation checks (`Total Assets = Total Liabilities + Equity`).
- Jaiprakash Power Ventures Ltd. has sharply reduced its debt in recent years. This model tests whether the current market price is supported by the company's cash flows.

### 2. Ratio & Solvency Analysis
- Evaluates operational efficiency, margin stability, and earnings quality across 10 historical years.
- Captures solvency recovery (Interest Coverage improving from **0.34x** to a peak of **3.94x**) and working capital dynamics (negative Cash Conversion Cycle driven by extended supplier payable days).

### 3. Statistical Forecasting (Linear Regression)
- Built 10-year Excel linear regressions (`SLOPE` and `INTERCEPT`) on revenue and EBITDA to study baseline trends through FY31E (supporting analysis; the DCF uses the growth and reinvestment approach below).

### 4. Cost of Capital & Beta Estimation
- Calculated 2-year weekly return regressions (**104 observations**) against the NIFTY 50 index and applied Blume’s adjustment to raw betas.
- Unlevered betas across 4 Indian power sector peers (NTPC, Adani Green, JSW Energy, NHPC, NLC India) to isolate a median asset beta of **0.57**, re-levered to JP Power’s **73.33%** target Debt/Equity structure (**0.97** levered beta).
- Derived a **16.25%** Cost of Equity (Risk-Free Rate: 7.31%, Equity Risk Premium: 9.23%) and **9.23%** After-Tax Cost of Debt, resulting in an institutional **13.28% WACC**.

### 5. Fundamental Growth & DCF Valuation
- Computed organic growth (**-1.65%**) by multiplying historical Return on Invested Capital (ROIC ~5%) by the reinvestment rate (-18.8%).
- Projected Free Cash Flows to Firm (FCFF) through FY32F using a mid-year discounting convention and Gordon Growth terminal value calculation.
- Included a two-way sensitivity matrix across WACC and terminal growth rates.

### 6. Relative Comps & Football Field Analysis
- Benchmarked JP Power against peer trading multiples (Median EV/EBITDA: **8.77x**, Median P/E: **13.25x**).
- Synthesized Bear, Base, and Bull DCF scenarios alongside relative peer multiples and 52-week trading ranges (**₹12.50 – ₹24.50**) into a professional Football Field chart.

## Limitations
- The DCF forecast uses an EBIT growth and reinvestment approach, not fully projected three statements.
- The peer set is small and mixes thermal, hydro, renewable and transmission businesses.
- Value is sensitive to WACC and terminal growth (see the sensitivity table on DCF Sheet).

---

## 🛠️ Tech Stack & Tools

- **Tool:** Microsoft Excel (Financial Modeling, Data Analysis ToolPak, Dynamic Arrays, Floating Bar Charts)
- **Core Methodologies:** 3-Statement Modeling, DCF (FCFF), CAPM, Peer Beta Unlevering, Linear Regression, Relative Multiples, Sensitivity Analysis
