# Finance Sample Data (Fictitious)

> ⚠️ **All data in this file is fictitious and for training only.** Vendor names, GSTINs, invoice numbers, MIRO numbers and amounts are invented. GSTINs are deliberately **FAKE** (pattern `NNAAAAA0000A1ZN`) and will not validate on any portal. Tax rates are illustrative. Product families are generic confectionery categories. Do not treat any number here as a real company figure.

> 💡 **Shortcut:** every table below is also available as a ready-made Excel or Word file in [Sample-Files](Sample-Files/). See [Finance/README.md](README.md#ready-made-sample-files).

## How to use these tables

1. Select a whole table on this page (start at the header row, drag to the last row) and copy it.
2. Open a new blank workbook in **Excel for the web** (or desktop Excel), click cell **A1**, and paste.
3. Select any cell inside the data and choose **Insert > Table** (tick "My table has headers").
4. **Save the workbook to OneDrive** with the file name suggested in each section. Copilot in Excel works only on saved OneDrive/SharePoint workbooks, and Cowork works only with files in OneDrive, SharePoint or Teams.

💡 If numbers paste as text, select the column and use **Data > Text to Columns > Finish**, or multiply by 1 with Paste Special.

---

## (a) Purchase Register - November 2026

**Save as:** `Purchase-Register-Nov26.xlsx` (table name suggestion: `PurchaseRegister`)

Company GST registrations used in this training (fictitious): Delhi, Haryana, Maharashtra, Tamil Nadu, Uttarakhand. Amounts in ₹ (rupees). Rule used: if the first two digits of the vendor GSTIN match the state of the receiving registration, CGST + SGST apply; otherwise IGST applies.

| Row | Posting Date | Vendor | Vendor Invoice No | Vendor GSTIN (FAKE) | Place of Supply/State | GL Account | GL Description | GST Rate % | Taxable Value | CGST | SGST | IGST | Total | MIRO Doc No |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 02-11-2026 | Alpha Sugars Ltd | ASL/26-27/0412 | 09AAAAA0001A1Z1 | Uttarakhand | 410100 | RM - Sugar & Glucose | 5 | 850000 | 0 | 0 | 42500 | 892500 | 5105600101 |
| 2 | 03-11-2026 | Bright Flex Packaging Pvt Ltd | BFP/1187 | 07AAAAA0002A1Z2 | Delhi | 420100 | PM - Wrappers & Film | 18 | 320000 | 28800 | 28800 | 0 | 377600 | 5105600102 |
| 3 | 04-11-2026 | Coastal Flavours & Colours LLP | CFC-2611-022 | 27AAAAA0003A1Z3 | Maharashtra | 410300 | RM - Flavours & Colours | 18 | 145000 | 13050 | 13050 | 0 | 171100 | 5105600103 |
| 4 | 05-11-2026 | Delta Freight Carriers | DFC/NOV/0098 | 06AAAAA0004A1Z4 | NCT of Delhi | 510100 | Freight Inward | 5 | 60000 | 0 | 0 | 3000 | 63000 | 5105600104 |
| 5 | 06-11-2026 | Evergreen Gum Base Industries | EGB/26/3310 | 24AAAAA0005A1Z5 | Uttarakhand | 410200 | RM - Gum Base | 18 | 540000 | 0 | 0 | 97200 | 637200 | 5105600105 |
| 6 | 07-11-2026 | Fine Cartons Pvt Ltd | FCP/0745 | 05AAAAA0006A1Z6 | Uttarakhand | 420200 | PM - Cartons | 12 | 210000 | 12600 | 12600 | 0 | 235200 | 5105600106 |
| 7 | 09-11-2026 | Golden Glucose Products | GGP/TN/5521 | 33AAAAA0007A1Z7 | Tamil Nadu | 410100 | RM - Sugar & Glucose | 12 | 380000 | 22800 | 22800 | 0 | 425600 | 5105600107 |
| 8 | 10-11-2026 | Hilltop Engineering Services | HES/2026/118 | 05AAAAA0008A1Z8 | Uttarakhand | 520100 | Repairs & Maintenance | 18 | 75000 | 6750 | 6750 | 0 | 88500 | 5105600108 |
| 9 | 11-11-2026 | Bright Flex Packaging Pvt Ltd | BFP/1203 | 07AAAAA0002A1Z2 | DL | 420100 | PM - Wrappers & Film | 18 | 180000 | 16200 | 16200 | 0 | 212400 | 5105600109 |
| 10 | 12-11-2026 | Alpha Sugars Ltd | ASL/26-27/0431 | 09AAAAA0001A1Z1 | Maharastra | 410100 | RM - Sugar & Glucose | 5 | 420000 | 0 | 0 | 21000 | 441000 | 5105600110 |
| 11 | 13-11-2026 | Coastal Flavours & Colours LLP | CFC-2611-031 | 27AAAAA0003A1Z3 | Tamil Nadu | 410300 | RM - Flavours & Colours | 18 | 95000 | 0 | 0 | 17100 | 112100 | 5105600111 |
| 12 | 16-11-2026 | Fine Cartons Pvt Ltd | FCP/0768 | 05AAAAA0006A1Z6 | Haryana | 420200 | PM - Cartons | 12 | 130000 | 0 | 0 | 15600 | 145600 | 5105600112 |
| 13 | 17-11-2026 | Delta Freight Carriers | DFC/NOV/0115 | 06AAAAA0004A1Z4 | Haryana | 510100 | Freight Inward | 5 | 48000 | 1200 | 1200 | 0 | 50400 | 5105600113 |
| 14 | 18-11-2026 | Evergreen Gum Base Industries | EGB/26/3342 | 24AAAAA0005A1Z5 | TN | 410200 | RM - Gum Base | 18 | 260000 | 0 | 0 | 46800 | 306800 | 5105600114 |
| 15 | 19-11-2026 | Golden Glucose Products | GGP/TN/5560 | 33AAAAA0007A1Z7 | Delhi | 410100 | RM - Sugar & Glucose | 12 | 150000 | 0 | 0 | 18000 | 168000 | 5105600115 |
| 16 | 20-11-2026 | Indus Print Solutions | IPS-0091 |  | Delhi | 420100 | PM - Wrappers & Film | 18 | 40000 | 0 | 0 | 7200 | 47200 | 5105600116 |
| 17 | 23-11-2026 | Hilltop Engineering Services | HES/2026/131 | 05AAAAA0008A1Z8 | Uttarakhand | 520100 | Repairs & Maintenance | 18 | 52000 | 0 | 0 | 9360 | 61360 | 5105600117 |
| 18 | 24-11-2026 | Coastal Flavours & Colours LLP | CFC-2611-047 | 27AAAAA0003A1Z3 | Maharashtra | 410300 | RM - Flavours & Colours | 18 | 88000 | 7920 | 7920 | 0 | 103840 | 5105600118 |
| 19 | 26-11-2026 | Alpha Sugars Ltd | ASL/26-27/0450 | 09AAAAA0001A1Z1 | Delhi | 410100 | RM - Sugar & Glucose | 5 | 600000 | 0 | 0 | 30000 | 630000 | 5105600119 |
| 20 | 06-11-2026 | Evergreen Gum Base Industries | EGB/26/3310 | 24AAAAA0005A1Z5 | Uttarakhand | 410200 | RM - Gum Base | 18 | 540000 | 0 | 0 | 97200 | 637200 | 5105600105 |

### Deliberate data-quality issues (for the "sanitise" step)

The register has been seeded with problems learners should find with Copilot. Don't show learners this list until after the exercise.

<details>
<summary>Trainer view: seeded issues</summary>

| # | Issue | Rows | Expected fix |
|---|---|---|---|
| 1 | Inconsistent state spellings for Delhi | 2 ("Delhi"), 4 ("NCT of Delhi"), 9 ("DL"), 15, 16, 19 | Standardise to "Delhi" |
| 2 | Inconsistent Tamil Nadu spelling | 7, 11 ("Tamil Nadu"), 14 ("TN") | Standardise to "Tamil Nadu" |
| 3 | Typo in Maharashtra | 10 ("Maharastra") | Standardise to "Maharashtra" |
| 4 | Duplicate posting | Row 20 duplicates row 5 (same vendor, invoice no and MIRO 5105600105) | Remove row 20 |
| 5 | Missing vendor GSTIN | Row 16 (Indus Print Solutions) | Flag for vendor master follow-up; ITC eligibility to be confirmed |
| 6 | IGST / CGST mismatch | Row 17: vendor GSTIN state 05 (Uttarakhand) = place of supply Uttarakhand, but IGST charged instead of CGST + SGST | Flag for correction with vendor / tax team |

</details>

---

## (b) GST Return Summary by State - November 2026 (GSTR-3B style ITC totals)

**Save as:** a second sheet `GST-Return-Summary` in the same workbook, or `GST-Return-Summary-Nov26.xlsx` (table name suggestion: `GSTReturn`)

Input tax credit as reported in the (fictitious) monthly return for each state registration. Amounts in ₹.

| State | Return Period | Taxable Value (Inward) | ITC IGST | ITC CGST | ITC SGST | Total ITC |
|---|---|---|---|---|---|---|
| Delhi | Nov-2026 | 1350000 | 58200 | 45000 | 45000 | 148200 |
| Haryana | Nov-2026 | 178000 | 15600 | 1200 | 1200 | 18000 |
| Maharashtra | Nov-2026 | 703000 | 30000 | 20970 | 20970 | 71940 |
| Tamil Nadu | Nov-2026 | 735000 | 63900 | 22800 | 22800 | 109500 |
| Uttarakhand | Nov-2026 | 1727000 | 149060 | 19350 | 19350 | 187760 |
| **Total** |  | **4693000** | **316760** | **109320** | **109320** | **535400** |

<details>
<summary>Trainer answer key: reconciliation of cleaned register vs return</summary>

Cleaned register = duplicate row 20 removed, state names standardised. Row 17 kept as booked (IGST) but flagged.

| State | Register Taxable Value | Register Total GST | Return Taxable Value | Return Total ITC | Variance (Return - Register) | Status |
|---|---|---|---|---|---|---|
| Delhi | 1350000 | 148200 | 1350000 | 148200 | 0 | Matched |
| Haryana | 178000 | 18000 | 178000 | 18000 | 0 | Matched |
| Maharashtra | 653000 | 62940 | 703000 | 71940 | 9000 | Variance - investigate |
| Tamil Nadu | 735000 | 109500 | 735000 | 109500 | 0 | Matched |
| Uttarakhand | 1727000 | 187760 | 1727000 | 187760 | 0 | Matched |

The single deliberate variance is **Maharashtra: ₹50000 taxable value / ₹9000 IGST** reported in the return but not found in the register (for example, an invoice claimed in the return but not yet posted in the books).

If learners reconcile the **raw** register (before removing the duplicate), Uttarakhand will also show a false variance of ₹540000 taxable value / ₹97200 IGST - this is the teaching point for sanitising first.

**Expected state-wise TB (taxable value by GL, cleaned register):**

| State | GL Account | GL Description | Taxable Value (₹) |
|---|---|---|---|
| Delhi | 410100 | RM - Sugar & Glucose | 750000 |
| Delhi | 420100 | PM - Wrappers & Film | 540000 |
| Delhi | 510100 | Freight Inward | 60000 |
| Haryana | 420200 | PM - Cartons | 130000 |
| Haryana | 510100 | Freight Inward | 48000 |
| Maharashtra | 410100 | RM - Sugar & Glucose | 420000 |
| Maharashtra | 410300 | RM - Flavours & Colours | 233000 |
| Tamil Nadu | 410100 | RM - Sugar & Glucose | 380000 |
| Tamil Nadu | 410200 | RM - Gum Base | 260000 |
| Tamil Nadu | 410300 | RM - Flavours & Colours | 95000 |
| Uttarakhand | 410100 | RM - Sugar & Glucose | 850000 |
| Uttarakhand | 410200 | RM - Gum Base | 540000 |
| Uttarakhand | 420200 | PM - Cartons | 210000 |
| Uttarakhand | 520100 | Repairs & Maintenance | 127000 |

</details>

---

## (c) IDS Computation Inputs and Scenario Assumptions

**Save as:** `IDS-Scenario-Inputs.xlsx` (two tables: `IDSBase` and `IDSScenarios`)

> ⚠️ The computation logic below is a **simplified, illustrative model created only for this training**. Replace it with your organisation's actual IDS computation logic, parameters and approvals in real work.

### Base inputs (₹ lakh)

| Parameter | Q1 FY27 (Apr-Jun 2026) | Q2 FY27 (Jul-Sep 2026) | Q3 FY27 (Oct-Dec 2026) | Q4 FY27 (Jan-Mar 2027) | Q1 FY28 (Apr-Jun 2027) |
|---|---|---|---|---|---|
| Sales | 4200 | 4500 | 5100 | 4800 | 4400 |
| Purchases (traded and other) | 900 | 950 | 1050 | 1000 | 940 |
| Stock transfer value (inter-state) | 1200 | 1300 | 1450 | 1350 | 1250 |
| RMPM cost | 1850 | 1980 | 2240 | 2100 | 1940 |
| Other operating costs | 620 | 640 | 700 | 680 | 650 |
| Eligible Capex incurred | 300 | 150 | 450 | 200 | 350 |

**Illustrative computed amount per quarter** = Sales - Purchases - RMPM cost - Other operating costs + Stock transfer pricing adjustment + Capex refund

### Scenario assumptions

| Scenario | Variable changed | Change | Applies from |
|---|---|---|---|
| Base | None | - | - |
| S1 | Sales (and RMPM cost moves with volume) | +6% | Q2 FY27 (Jul 2026) |
| S2 | RMPM cost (mid-year price change) | +8% | Q3 FY27 (Oct 2026) |
| S3 | Stock transfer pricing adjustment | +3% of stock transfer value | All quarters |
| S4 | Capex refund | 20% of eligible Capex incurred | Q1 FY28 (Apr 2027) |
| S5 | Combined S1 + S2 + S3 + S4 | as above | as above |

Other parameters (fixed in all scenarios for this exercise): Purchases and Other operating costs unchanged; no change in tax rates.

<details>
<summary>Trainer answer key: scenario results (₹ lakh)</summary>

| Scenario | Q1 FY27 | Q2 FY27 | Q3 FY27 | Q4 FY27 | Q1 FY28 | Total (5 quarters) | Change vs Base |
|---|---|---|---|---|---|---|---|
| Base | 830 | 930 | 1110 | 1020 | 870 | 4760 | 0 |
| S1 Sales +6% from Q2 FY27 (RMPM moves with volume) | 830 | 1081.2 | 1281.6 | 1182 | 1017.6 | 5392.4 | 632.4 |
| S2 RMPM cost +8% from Q3 FY27 (Oct 2026) | 830 | 930 | 930.8 | 852 | 714.8 | 4257.6 | -502.4 |
| S3 Stock transfer pricing adjustment +3% | 866 | 969 | 1153.5 | 1060.5 | 907.5 | 4956.5 | 196.5 |
| S4 Capex refund 20% from Q1 FY28 (Apr 2027) | 830 | 930 | 1110 | 1020 | 940 | 4830 | 70 |
| S5 Combined S1+S2+S3+S4 | 866 | 1120.2 | 1135.1 | 1044.4 | 960.6 | 5126.3 | 366.3 |

**Sensitivity - RMPM cost change applied to all quarters (all else Base):**

| RMPM change | Total (5 quarters) | Change vs Base |
|---|---|---|
| -4% | 5164.4 | 404.4 |
| -2% | 4962.2 | 202.2 |
| +0% | 4760 | 0 |
| +2% | 4557.8 | -202.2 |
| +4% | 4355.6 | -404.4 |
| +6% | 4153.4 | -606.6 |
| +8% | 3951.2 | -808.8 |

Rule of thumb for the debrief: every 1% change in RMPM cost moves the 5-quarter total by about ₹101.1 lakh.

</details>

---

## (d) MIRO Invoice Request List

**Save as:** `MIRO-Request-List.xlsx` (table name suggestion: `MIROList`)

The list Finance would receive while actualising an IDS computation: "please pull these invoices". All MIRO numbers also appear in the purchase register in section (a). Amounts in ₹.

| MIRO Doc No | Expected Vendor | Vendor Invoice No | Invoice Date | Taxable Value | Total GST | Invoice Total | Expected Location | Folder Status (trainer only) |
|---|---|---|---|---|---|---|---|---|
| 5105600101 | Alpha Sugars Ltd | ASL/26-27/0412 | 02-11-2026 | 850000 | 42500 | 892500 | Invoices-Location-A (OneDrive) | Available |
| 5105600102 | Bright Flex Packaging Pvt Ltd | BFP/1187 | 03-11-2026 | 320000 | 57600 | 377600 | Invoices-Location-A (OneDrive) | Available |
| 5105600103 | Coastal Flavours & Colours LLP | CFC-2611-022 | 04-11-2026 | 145000 | 26100 | 171100 | Invoices-Location-A (OneDrive) | Available |
| 5105600105 | Evergreen Gum Base Industries | EGB/26/3310 | 06-11-2026 | 540000 | 97200 | 637200 | Invoices-Location-A (OneDrive) | Available |
| 5105600106 | Fine Cartons Pvt Ltd | FCP/0745 | 07-11-2026 | 210000 | 25200 | 235200 | Invoices-Location-B (SharePoint or second OneDrive folder) | Available |
| 5105600107 | Golden Glucose Products | GGP/TN/5521 | 09-11-2026 | 380000 | 45600 | 425600 | Invoices-Location-B (SharePoint or second OneDrive folder) | Not found in folder |
| 5105600109 | Bright Flex Packaging Pvt Ltd | BFP/1203 | 11-11-2026 | 180000 | 32400 | 212400 | Invoices-Location-B (SharePoint or second OneDrive folder) | Available |
| 5105600112 | Fine Cartons Pvt Ltd | FCP/0768 | 16-11-2026 | 130000 | 15600 | 145600 | Invoices-Location-B (SharePoint or second OneDrive folder) | Not found in folder |

💡 For the live demo, **remove the last column** before saving. The two "Not found in folder" invoices are intentionally not created as files, so Cowork should list them as exceptions.

---

## (e) Monthly Management Letter Data - Business Unit (Illustrative)

**Save as:** `MgmtLetter-Data-Nov26.xlsx` (tables: `PL`, `KPI`, `FamilySales`)

### P&L summary (₹ lakh)

| Month | Line Item | Actual | Budget | Last Year |
|---|---|---|---|---|
| Sep-2026 | Gross Sales | 1620 | 1580 | 1495 |
| Sep-2026 | Trade Discounts | 146 | 138 | 131 |
| Sep-2026 | Net Sales | 1474 | 1442 | 1364 |
| Sep-2026 | Material Cost (RMPM) | 760 | 745 | 712 |
| Sep-2026 | Gross Margin | 714 | 697 | 652 |
| Sep-2026 | Advertising & Promotion | 118 | 125 | 110 |
| Sep-2026 | Employee Cost | 142 | 140 | 131 |
| Sep-2026 | Other Overheads | 171 | 165 | 158 |
| Sep-2026 | EBITDA | 283 | 267 | 253 |
| Oct-2026 | Gross Sales | 1785 | 1760 | 1650 |
| Oct-2026 | Trade Discounts | 163 | 155 | 147 |
| Oct-2026 | Net Sales | 1622 | 1605 | 1503 |
| Oct-2026 | Material Cost (RMPM) | 842 | 820 | 786 |
| Oct-2026 | Gross Margin | 780 | 785 | 717 |
| Oct-2026 | Advertising & Promotion | 140 | 150 | 131 |
| Oct-2026 | Employee Cost | 144 | 141 | 133 |
| Oct-2026 | Other Overheads | 176 | 170 | 162 |
| Oct-2026 | EBITDA | 320 | 324 | 291 |
| Nov-2026 | Gross Sales | 1702 | 1735 | 1598 |
| Nov-2026 | Trade Discounts | 158 | 150 | 140 |
| Nov-2026 | Net Sales | 1544 | 1585 | 1458 |
| Nov-2026 | Material Cost (RMPM) | 829 | 806 | 751 |
| Nov-2026 | Gross Margin | 715 | 779 | 707 |
| Nov-2026 | Advertising & Promotion | 152 | 138 | 121 |
| Nov-2026 | Employee Cost | 143 | 142 | 134 |
| Nov-2026 | Other Overheads | 174 | 168 | 160 |
| Nov-2026 | EBITDA | 246 | 331 | 292 |

Check: Net Sales = Gross Sales - Trade Discounts; Gross Margin = Net Sales - Material Cost; EBITDA = Gross Margin - A&P - Employee Cost - Other Overheads.

### KPIs

| Month | KPI | Actual | Budget | Last Year |
|---|---|---|---|---|
| Sep-2026 | Gross Margin % | 48.4 | 48.3 | 47.8 |
| Sep-2026 | EBITDA % | 19.2 | 18.5 | 18.5 |
| Sep-2026 | A&P % of Net Sales | 8.0 | 8.7 | 8.1 |
| Sep-2026 | Sales Volume (tonnes) | 1385 | 1360 | 1310 |
| Sep-2026 | Debtor Days | 38 | 35 | 40 |
| Sep-2026 | Inventory Days | 46 | 45 | 49 |
| Oct-2026 | Gross Margin % | 48.1 | 48.9 | 47.7 |
| Oct-2026 | EBITDA % | 19.7 | 20.2 | 19.4 |
| Oct-2026 | A&P % of Net Sales | 8.6 | 9.3 | 8.7 |
| Oct-2026 | Sales Volume (tonnes) | 1512 | 1495 | 1440 |
| Oct-2026 | Debtor Days | 37 | 35 | 39 |
| Oct-2026 | Inventory Days | 44 | 45 | 47 |
| Nov-2026 | Gross Margin % | 46.3 | 49.1 | 48.5 |
| Nov-2026 | EBITDA % | 15.9 | 20.9 | 20.0 |
| Nov-2026 | A&P % of Net Sales | 9.8 | 8.7 | 8.3 |
| Nov-2026 | Sales Volume (tonnes) | 1430 | 1470 | 1372 |
| Nov-2026 | Debtor Days | 41 | 35 | 40 |
| Nov-2026 | Inventory Days | 49 | 45 | 48 |

### Net sales by product family - November 2026 (₹ lakh)

| Product Family | Actual | Budget | Last Year | Variance vs Budget | Growth vs LY % |
|---|---|---|---|---|---|
| Hard Candy | 463 | 460 | 452 | 3 | 2.4 |
| Chewing Gum | 371 | 412 | 350 | -41 | 6.0 |
| Lollipops | 278 | 285 | 248 | -7 | 12.1 |
| Mints | 247 | 238 | 233 | 9 | 6.0 |
| Chewy Candy | 185 | 190 | 175 | -5 | 5.7 |
| **Total** | 1544 | 1585 | 1458 | -41 | 5.9 |

<details>
<summary>Trainer answer key: November headline messages</summary>

- Net Sales ₹1544 lakh vs budget ₹1585 lakh (variance -41) and last year ₹1458 lakh (growth 5.9%).
- EBITDA ₹246 lakh vs budget ₹331 lakh (variance -85) and last year ₹292 lakh.
- Net Sales beat budget in September and October but fell below budget in November; A&P is above budget and debtor days have risen to 41 vs 35 budget - good talking points for commentary.
- Chewing Gum is the largest shortfall vs budget at product-family level.

</details>

---

## (f) IBP Demand and Supply Plan by Product Family

**Save as:** `IBP-Plan-Q4FY27.xlsx` (table name suggestion: `IBP`)

Output of the (fictitious) demand and supply planning meeting. Volumes in tonnes; price and standard cost in ₹ per kg.

| Product Family | Month | Demand Volume (t) | Supply Plan Volume (t) | Net Price (₹/kg) | Standard Cost (₹/kg) |
|---|---|---|---|---|---|
| Hard Candy | Jan-2027 | 420 | 400 | 210 | 128 |
| Hard Candy | Feb-2027 | 410 | 410 | 210 | 128 |
| Hard Candy | Mar-2027 | 450 | 430 | 212 | 130 |
| Chewing Gum | Jan-2027 | 310 | 295 | 340 | 190 |
| Chewing Gum | Feb-2027 | 300 | 300 | 340 | 190 |
| Chewing Gum | Mar-2027 | 330 | 310 | 345 | 194 |
| Lollipops | Jan-2027 | 260 | 260 | 260 | 150 |
| Lollipops | Feb-2027 | 250 | 240 | 260 | 150 |
| Lollipops | Mar-2027 | 280 | 270 | 262 | 152 |
| Mints | Jan-2027 | 180 | 170 | 420 | 230 |
| Mints | Feb-2027 | 175 | 175 | 420 | 230 |
| Mints | Mar-2027 | 195 | 185 | 425 | 233 |
| Chewy Candy | Jan-2027 | 220 | 210 | 240 | 142 |
| Chewy Candy | Feb-2027 | 215 | 215 | 240 | 142 |
| Chewy Candy | Mar-2027 | 235 | 225 | 242 | 144 |

Conversion used for financial format: ₹ lakh = tonnes x 1000 x ₹/kg / 100000 = **tonnes x ₹/kg / 100**.

<details>
<summary>Trainer answer key: financial view per product family, Jan-Mar 2027 total</summary>

| Product Family | Demand (t) | Supply (t) | Fill Rate % | Revenue (₹ lakh) | Std Cost (₹ lakh) | Gross Margin (₹ lakh) | GM % | Revenue at Risk (₹ lakh) |
|---|---|---|---|---|---|---|---|---|
| Hard Candy | 1280 | 1240 | 96.9 | 2612.60 | 1595.80 | 1016.80 | 38.9 | 84.40 |
| Chewing Gum | 940 | 905 | 96.3 | 3092.50 | 1731.90 | 1360.60 | 44.0 | 120.00 |
| Lollipops | 790 | 770 | 97.5 | 2007.40 | 1160.40 | 847.00 | 42.2 | 52.20 |
| Mints | 550 | 530 | 96.4 | 2235.25 | 1224.55 | 1010.70 | 45.2 | 84.50 |
| Chewy Candy | 670 | 650 | 97.0 | 1564.50 | 927.50 | 637.00 | 40.7 | 48.20 |
| **Total** | 4230 | 4095 | 96.8 | 11512.25 | 6640.15 | 4872.10 | 42.3 |  |

Revenue at risk = (Demand - Supply) x Net Price / 100.

</details>
