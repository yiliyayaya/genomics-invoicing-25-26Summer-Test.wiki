### Welcome to the genomics-invoicing-25-26Summer-Test wiki! 👋

This handbook provides instructions for accessing the web application and managing the master spreadsheet.

---

## Part 1: Online Access & Workflow

This section outlines how to access the application and generate quotes. **No software installation is required.**

### 1. Access the App
* **Link:** [https://genomics-invoicing-demo.shinyapps.io/GI-Test/](https://genomics-invoicing-demo.shinyapps.io/GI-Test/)
* **Demo Video:** [Click here to watch the workflow](https://wehieduau.sharepoint.com/sites/StudentInternGroupatWEHI/_layouts/15/stream.aspx?id=%2Fsites%2FStudentInternGroupatWEHI%2FShared%20Documents%2FGenomics%20Invoicing%2F2025%2026%20Summer%2FProject%20Methodology%2FDemoVideo%5FPleaseDontMove%2EMOV&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2E6474847c%2D782f%2D4301%2Daf2e%2D354cbd5b169a).

### 2. Usage Steps

#### Step 1: Get the Template
1. Open the App link above.
2. Click the **"Download Template (.xlsx)"** button in the sidebar (top left).
3. Save the file `master_spreadsheet_25_26_summer.xlsx` to your computer.

<img width="700" height="400" alt="Step 1 Screenshot" src="https://github.com/user-attachments/assets/af52ee2f-0142-41cc-bc8c-d6161a8009da" />

#### Step 2: Fill Data & Upload
1. Open the downloaded Excel file.
2. Update items or prices as needed (follow the rules in **Part 2**).
3. In the App sidebar, click **"Browse"** to upload your modified file.
4. Select a platform.

<img width="700" height="400" alt="Step 2 Screenshot" src="https://github.com/user-attachments/assets/768f5d86-8c5e-49c3-bcb4-1ee9acf75c48" />


#### Step 3: Configuration & Export
1. **Select Items:** Use "Tab 2" and "Tab 3" to filter and add items/processing to your quote.

<img width="700" height="400" alt="Step 3 Select Items" src="https://github.com/user-attachments/assets/97d0354b-fab8-4728-a17f-3c79203051a6" />

2. **Configure Project:** Go to "Tab 4 (Final Quote)" and select the **Project Type** (e.g., Internal/External).

<img width="700" height="400" alt="Step 3 Config 1" src="https://github.com/user-attachments/assets/2a112613-5a20-4e93-ad95-67c6c6e9189f" />
<img width="700" height="400" alt="Step 3 Config 2" src="https://github.com/user-attachments/assets/340f0f31-c785-4685-9f67-1fdeaba806ff" />

3. **Download:** Click **"Download PDF Invoice"** or **"Download .xlsx"**.

<img width="700" height="400" alt="Step 3 Download" src="https://github.com/user-attachments/assets/9d151d36-dbba-42c2-b695-86ce147b53da" />

> **Note:** The first PDF generation involves a one-time background setup (TinyTeX), which may take a few minutes. Subsequent downloads will be instantaneous.

---

## Part 2: Spreadsheet Management Rules

To ensure the App functions correctly, the Excel file must follow these strict formatting rules.

### ⚠️ Critical Requirements
* **Never** reorder or delete columns.
* **Never** reorder or delete Sheets 1, 2, or 3.

### 🔧 Detailed Maintenance Guide

#### 1. To Edit Items (Sheet 1: Price List)
* **Add New Item:** Add a new row below the heading. Fill in all fields (Brand, Item, Base_Cost, etc.).
* **Delete Item:** Delete the entire row.

#### 2. To Edit Services (Sheet 2: Processing Charges)
* **Add New Service:** Add a new row below the heading. Fill in all fields (Group, Service, Base_Price, etc.).
* **Delete Service:** Delete the entire row.

#### 3. To Edit Pricing Logic (Sheet 3: Config)
* **What to Edit:** You should **ONLY** modify the numerical values in the **"Amount" (Column 3)**.
* **What NOT to Edit:** Do not change the "Type" names (Column 1) or add new rows. The App relies on specific row numbers for calculations.