# ETI Calculator for EMP201 Declarations - Specification Document

## 1. Project Overview

**Project Name:** ETI Calculator for EMP201 Declarations  
**Project Type:** Single-Page HTML Web Application  
**Core Functionality:** Extract employee payroll data from SAGE PDF documents, calculate Employment Tax Incentive (ETI) according to SARS requirements, and generate Excel outputs for EMP201 declarations.  
**Target Users:** Payroll administrators and small-to-medium business owners using SAGE Payroll in South Africa.

---

## 2. UI/UX Specification

### 2.1 Layout Structure

**Page Sections:**
1. **Header** - Application title, SARS reference, and brief description
2. **File Upload Section** - Drag-and-drop zone for PDF files
3. **Data Mapping Section** - Column mapping interface (if needed)
4. **Employee Data Table** - Editable table with all employee records
5. **ETI Calculation Section** - Month/year selector, calculation button, summary panel
6. **Export Section** - Excel export buttons

**Responsive Breakpoints:**
- Desktop: ≥1024px
- Tablet: 768px - 1023px
- Mobile: <768px

### 2.2 Visual Design

**Color Palette:**
- Primary: `#1a365d` (Navy Blue - trustworthy, corporate)
- Secondary: `#2d3748` (Dark Grey)
- Accent: `#38a169` (Green - success/qualifying)
- Warning: `#d69e2e` (Amber)
- Error: `#c53030` (Red - non-qualifying)
- Background: `#f7fafc` (Light grey)
- Card Background: `#ffffff` (White)
- Text Primary: `#1a202c`
- Text Secondary: `#718096`

**Typography:**
- Font Family: 'Segoe UI', system-ui, sans-serif
- Heading 1: 28px, font-weight 700
- Heading 2: 22px, font-weight 600
- Heading 3: 18px, font-weight 600
- Body: 15px, font-weight 400
- Small: 13px, font-weight 400

**Spacing System:**
- Base unit: 8px
- Section padding: 32px
- Card padding: 24px
- Element spacing: 16px
- Tight spacing: 8px

**Visual Effects:**
- Card shadows: `0 4px 6px rgba(0, 0, 0, 0.07)`
- Hover transitions: 0.2s ease-in-out
- Border radius: 8px (cards), 4px (inputs/buttons)

### 2.3 Components

**Header Component:**
- Application title "ETI Calculator for EMP201 Declarations"
- SARS reference text
- Brief description

**File Upload Zone:**
- Dashed border drag-and-drop area
- File type indicator (PDF)
- Upload status with filename and size
- Preview of extracted data (first 5 records)
- Progress indicator during extraction

**Data Table:**
- Columns: Employee #, Full Name, ID Number, DOB, Age, Department, Gross Remuneration, PAYE, UIF, Hours Worked, ETI Qualifying, ETI Amount, Actions
- Sortable headers (click to sort)
- Search input field
- Pagination (50 records/page)
- Edit/Delete action buttons
- Inline editing capability
- Status indicators (green/amber/red)

**ETI Calculation Panel:**
- Month/Year dropdown selector
- "Calculate ETI" primary button
- Summary cards showing:
  - Total Employees
  - Qualifying Employees
  - Total Gross Remuneration
  - Total Calculated ETI
  - Total PAYE Liability
  - ETI Claimable (after PAYE limitation)
- Detailed breakdown table with calculation formulas

**Export Section:**
- "Export Employee Master Data" button
- "Export Monthly ETI Calculation" button
- Download status feedback

**Component States:**
- Default: Standard appearance
- Hover: Slight background color change, cursor pointer
- Active/Pressed: Darker shade
- Disabled: 50% opacity, no pointer events
- Loading: Spinner animation
- Error: Red border, error message

---

## 3. Functionality Specification

### 3.1 Core Features

**PDF Data Extraction:**
- Accept PDF files via drag-drop or file browser
- Parse SAGE payroll register PDF documents
- Extract: Employee number, name, ID, DOB, employment status, department, salary, overtime, allowances, bonuses, PAYE, UIF, SDL, pension, medical aid
- Extract: Payroll period, company name, tax reference, total employees

**Data Validation:**
- Validate South African ID format (13 digits)
- Validate date formats and logical consistency
- Verify numeric fields contain valid monetary values
- Flag records with missing critical information

**Data Editing:**
- Display extracted data in editable table
- Support inline editing for all fields
- Appropriate input controls (text, date picker, numeric)
- Manual correction of parsing errors

### 3.2 ETI Calculation Logic

**Qualifying Employee Criteria:**
- Age: 18-29 years (as of Feb 28 of tax year)
- Valid SA ID or work permit/passport
- Not a director or shareholder
- Works >20 hours/month
- Not a "connected person" to employer
- First-time employee OR new contract from Oct 1, 2013+

**Monthly ETI Formula (SARS):**
| Monthly Remuneration | ETI Calculation |
|---------------------|-----------------|
| R0 - R2,000 | ETI = 0.5 × (R2,000 - remuneration) + R1,000 |
| R2,001 - R4,000 | ETI = 0.25 × (R4,000 - remuneration) |
| R4,001 - R6,000 | ETI = 0.125 × (R6,000 - remuneration) |
| >R6,000 | ETI = R0 |

**Constraints:**
- Maximum ETI per month: R1,000
- Maximum cumulative ETI: R24,000 (24 months)
- ETI cannot exceed PAYE liability
- Part-time: ETI × (hours worked / 160)

**Implementation:**
- Calculate employee age as of Feb 28 of tax year
- Track cumulative ETI per employee
- Implement PAYE limitation logic
- Flag employees at 24-month maximum

### 3.3 Excel Export

**Employee Master Data Export:**
- All employee records with all fields
- Format: .xlsx
- Suitable for payroll records

**Monthly ETI Calculation Export:**
- Month/Year header
- Per-employee breakdown with formulas
- Summary totals
- Format: .xlsx
- Suitable for EMP201 supporting documentation

### 3.4 User Interactions and Flows

1. **Upload Flow:**
   - User drags PDF or clicks to browse
   - File is processed (show progress)
   - Preview data displayed
   - User reviews and edits if needed

2. **Calculation Flow:**
   - User selects month/year
   - Clicks "Calculate ETI"
   - System validates data
   - Calculations performed
   - Results displayed with summary

3. **Export Flow:**
   - User clicks export button
   - Excel file generated
   - Download initiated

### 3.5 Edge Cases

- Empty PDF or unparseable document
- Missing critical employee data
- Employee with no ID number
- Multiple employees with same ID
- PAYE = 0 (no ETI claimable)
- Employee exceeding 24-month limit
- Part-time employee calculations
- Tax year boundary calculations

---

## 4. Technical Implementation

### 4.1 Libraries

- **PDF.js**: PDF parsing and text extraction
- **SheetJS (xlsx)**: Excel file generation
- **No framework**: Vanilla JavaScript for simplicity

### 4.2 Data Structure

```
javascript
Employee {
  employeeNumber: string,
  fullName: string,
  idNumber: string,
  dateOfBirth: Date,
  age: number,
  employmentStatus: string,
  department: string,
  grossRemuneration: number,
  overtime: number,
  allowances: number,
  bonuses: number,
  paye: number,
  uif: number,
  sdl: number,
  pension: number,
  medicalAid: number,
  hoursWorked: number,
  etiQualifying: boolean,
  etiAmount: number,
  cumulativeETI: number,
  monthsEmployed: number
}
```

### 4.3 File Structure

```
ETI-Calculator/
├── index.html          (Main application)
├── SPEC.md            (This specification)
└── (all JS/CSS inline for single-file deployment)
```

---

## 5. Acceptance Criteria

### 5.1 Success Conditions

1. ✓ Application loads without errors
2. ✓ PDF upload and parsing works for SAGE payroll registers
3. ✓ Data displays in editable table format
4. ✓ ETI calculation follows SARS formula exactly
5. ✓ Age calculation correct as of Feb 28
6. ✓ PAYE limitation enforced
7. ✓ Cumulative ETI tracking works
8. ✓ Part-time employee calculations correct
9. ✓ Excel exports generate valid .xlsx files
10. ✓ Responsive design works on all breakpoints

### 5.2 Visual Checkpoints

1. Header displays with proper branding
2. File upload zone has clear visual feedback
3. Data table is sortable and searchable
4. Status indicators use correct colors
5. Summary cards display calculated values
6. Export buttons provide feedback
7. Mobile layout is usable
8. All hover/active states work

---

## 6. Sample Test Data

For testing, the following scenarios should work:

1. **Qualifying Employee (R5,000/month, age 25):**
   - ETI = 0.125 × (R6,000 - R5,000) = R125

2. **High Earner (R10,000/month):**
   - ETI = R0 (above threshold)

3. **Maximum ETI (R1,000/month employee):**
   - ETI capped at R1,000

4. **Part-time (80 hours):**
   - ETI = calculated × (80/160) = 50%

5. **PAYE Limitation:**
   - If ETI = R500 but PAYE = R300, claim = R300
