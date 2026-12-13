# Finance Demo 04 - Invoice Retrieval by MIRO Number with Cowork

| | |
|---|---|
| **Module** | 5. Automation with Cowork |
| **Time slot (IST)** | 3:05-3:50 PM (joint demo 3:05-3:17, follow-along 3:19-3:44) |
| **Duration** | About 15 minutes hands-on (plus 5-10 min set-up if you create the invoice files yourself) |
| **Tool(s)** | Copilot Cowork |
| **Use case mapped** | **F3** Automated extraction of purchase invoices from multiple SharePoint/OneDrive locations using SAP MIRO numbers, during actualisation of IDS computations |
| **Difficulty** | Intermediate |
| **What you'll produce** | An Excel register `MIRO-Invoice-Register.xlsx` with key invoice fields and file links, plus an **Exceptions** sheet (not found / amount mismatch) |

[← Finance index](README.md) | [Sample data (d)](Sample-Data.md#d-miro-invoice-request-list)

---

## Before you start

- Copy **Sample-Data.md → (d) MIRO Invoice Request List** into Excel, **delete the last column "Folder Status (trainer only)"**, make it a table and save as `Copilot-Training/Finance/MIRO-Request-List.xlsx`.
- Create two folders: `Copilot-Training/Invoices-Location-A` (OneDrive) and `Invoices-Location-B` (a SharePoint document library you can edit, or a second OneDrive folder `Copilot-Training/Invoices-Location-B`).
- Create **six** sample invoice files from the template below (Word or PDF - "Save as PDF" in Word is fine) and put them in the folders shown. The trainer may share a ready-made folder instead.
- Remember: Cowork works with files in OneDrive, SharePoint and Teams only, and sees only folders **you** have access to.

### Sample invoice template (fictitious)

Create one file per row. File name = `INV_<Vendor Invoice No with / replaced by ->.docx` (for example `INV_ASL-26-27-0412.docx`). Note the file name does **not** contain the MIRO number - in real life, the MIRO number is often written on the invoice copy, not in the file name.

```text
TAX INVOICE  (FICTITIOUS - FOR TRAINING ONLY)
Supplier: <Vendor>
Supplier GSTIN: <Vendor GSTIN>  (FAKE)
Bill to: Sample Confectionery Co. (Fictitious), <State> registration, GSTIN <Buyer GSTIN> (FAKE)
Invoice No: <Vendor Invoice No>        Invoice Date: <Invoice Date>
SAP MIRO Doc No (written on receipt): <MIRO Doc No>

Description                         Taxable Value (₹)
<GL Description> - November supply   <Taxable Value>
CGST                                 <CGST>
SGST                                 <SGST>
IGST                                 <IGST>
Invoice Total                        <Total>
```

| File | Folder | MIRO Doc No | Vendor | Vendor GSTIN (FAKE) | Invoice No | Date | Taxable | CGST | SGST | IGST | Total | Bill-to state / buyer GSTIN (FAKE) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| INV_ASL-26-27-0412 | Location-A | 5105600101 | Alpha Sugars Ltd | 09AAAAA0001A1Z1 | ASL/26-27/0412 | 02-11-2026 | 850000 | 0 | 0 | 42500 | 892500 | Uttarakhand / 05ZZZZZ9999Z1Z5 |
| INV_BFP-1187 | Location-A | 5105600102 | Bright Flex Packaging Pvt Ltd | 07AAAAA0002A1Z2 | BFP/1187 | 03-11-2026 | 320000 | 28800 | 28800 | 0 | 377600 | Delhi / 07ZZZZZ9999Z1Z7 |
| INV_CFC-2611-022 | Location-A | 5105600103 | Coastal Flavours & Colours LLP | 27AAAAA0003A1Z3 | CFC-2611-022 | 04-11-2026 | **154000** | **13860** | **13860** | 0 | **181720** | Maharashtra / 27ZZZZZ9999Z1Z2 |
| INV_EGB-26-3310 | Location-A | 5105600105 | Evergreen Gum Base Industries | 24AAAAA0005A1Z5 | EGB/26/3310 | 06-11-2026 | 540000 | 0 | 0 | 97200 | 637200 | Uttarakhand / 05ZZZZZ9999Z1Z5 |
| INV_FCP-0745 | Location-B | 5105600106 | Fine Cartons Pvt Ltd | 05AAAAA0006A1Z6 | FCP/0745 | 07-11-2026 | 210000 | 12600 | 12600 | 0 | 235200 | Uttarakhand / 05ZZZZZ9999Z1Z5 |
| INV_BFP-1203 | Location-B | 5105600109 | Bright Flex Packaging Pvt Ltd | 07AAAAA0002A1Z2 | BFP/1203 | 11-11-2026 | 180000 | 16200 | 16200 | 0 | 212400 | Delhi / 07ZZZZZ9999Z1Z7 |

**Deliberate exceptions built in:**
- MIRO **5105600107** and **5105600112** have **no file** in either folder → should appear as "Not found".
- The file for MIRO **5105600103** shows taxable value ₹154000 (total ₹181720), but the request list says ₹145000 (total ₹171100) → should appear as "Amount mismatch".

---

## Steps

### Step 1 - Open Cowork and state the goal

Open **Cowork** in the Microsoft 365 Copilot app and enter:

```text
Goal: Build a register of supporting purchase invoices for an IDS computation actualisation.
Source: The MIRO numbers in /MIRO-Request-List.xlsx. Search for the invoices in these two folders only: Copilot-Training/Invoices-Location-A and Invoices-Location-B. The MIRO number is written inside each invoice file, not in the file name.
Deliverable: A new Excel workbook "MIRO-Invoice-Register" in Copilot-Training/Finance with sheet "Register" (MIRO Doc No, Vendor, Vendor GSTIN, Invoice No, Invoice Date, Taxable Value, CGST, SGST, IGST, Total, File name, Link to file) and sheet "Exceptions" (MIRO numbers not found, and any invoice whose amounts differ from the request list, showing both values).
Boundaries: Don't move, rename, share or delete any file. Show me your plan before you start.
```

✅ **What you should see:** Cowork replies with a **plan** - for example: read the request list, search both folders, open each invoice, extract fields, compare to the request list, create the workbook. Check that it names the right folders.

### Step 2 - Approve or adjust the plan

If the plan is right:

```text
The plan looks good. Go ahead.
```

If not, correct it in one sentence (for example, "Also search subfolders of Invoices-Location-B").

✅ **What you should see:** Cowork starts working and shows progress as it reads files. The task appears in **Recent** with status **In progress**.

### Step 3 - Handle any approval request

If Cowork asks for approval (for example, to create or upload the new file), read the card carefully and choose **Approve**. Use **Cancel** if the action is not what you asked for. Avoid **Always allow** for file actions while you are learning.

✅ **What you should see:** The task continues after your approval. If you leave it, the task waits under the **Needs input** filter in Recent - you can come back and resume.

### Step 4 - Review the register

Open `MIRO-Invoice-Register.xlsx` when Cowork reports it's done.

✅ **What you should see:** **6 rows** in Register (MIROs 101, 102, 103, 105, 106, 109) with links to the files, and an Exceptions sheet with **107 and 112 not found** and **103 amount mismatch** (₹154000 in file vs ₹145000 requested).

### Step 5 - Ask Cowork to explain its checks

```text
For each row in the register, tell me which file you used and how you matched it to the MIRO number. Were any values uncertain?
```

✅ **What you should see:** A file-by-file explanation. This is your audit trail - save it into a "Notes" sheet if useful.

### Step 6 - Refine the deliverable

```text
In the register, add a column "Match status" (Matched / Amount mismatch) and a total row. On the Exceptions sheet, add a column "Suggested next action" (for example, "Request copy from vendor", "Check MIRO posting in SAP").
```

✅ **What you should see:** The workbook is updated with the new columns.

### Step 7 - Draft the follow-up (don't send)

```text
Draft an email to the accounts payable team asking for copies of the invoices for MIRO 5105600107 and 5105600112, and to confirm the correct amount for MIRO 5105600103. Show me the draft - don't send it.
```

✅ **What you should see:** A draft for you to review. If you later ask Cowork to send it, it will ask for **approval** first.

### Step 8 - Check credits used

```text
/cost
```

✅ **What you should see:** The Copilot Credits used by this Cowork conversation. Note it down - you'll use it to judge value vs effort.

---

## If Copilot does something different

| What happens | Why | What to do |
|---|---|---|
| "Can't find the folder" | Folder name differs, or it's on your PC (not OneDrive) | Give the full path or paste the folder link; make sure files are in OneDrive/SharePoint |
| Only searches file names | It wasn't told the MIRO is inside the file | Repeat: "the MIRO number is written inside each invoice" |
| Misses the amount mismatch | It didn't compare values | Ask: "Compare each invoice's taxable value and total with the request list" |
| Task stuck "In progress" or "Needs input" | Waiting for your approval | Open the task from **Recent** and respond |
| Fields wrong on a PDF | Scanned/image PDF | Use text-based files; real scanned invoices may need OCR / AI Builder |

---

## Verify before you trust it

- [ ] Every row's MIRO number, invoice number and total match the source file (open at least 2)
- [ ] Exceptions list is complete - 8 requested = 6 found + 2 not found
- [ ] No files were moved, renamed or deleted
- [ ] No email was sent without your approval
- [ ] Credits used (`/cost`) are reasonable for the time saved

---

## Time-saver insight

During IDS actualisation, finding supporting invoices for a list of MIRO numbers across several SharePoint/OneDrive locations can take hours. Cowork can search, open, extract and reconcile while you work on something else, and gives you a clean exception list to chase.

**What's realistic:** Cowork is ideal for **your own** batches (tens of invoices) from text-based files you can access. For **high volumes** or scanned invoices at scale, use AI Builder document processing with **Power Automate** or a **Copilot Studio** solution. Copilot does not read SAP directly - work from the MIRO list exported from SAP.
