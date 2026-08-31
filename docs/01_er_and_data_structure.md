# 1. ER Diagram & Data Structure (Free Plan Optimized Architecture)

## Executive Summary: Free Plan Module Optimization
In Zoho CRM Free & Standard edition tiers, custom module creation is capped. To deliver a production-grade School Management System without requiring paid custom module upgrades, the architecture maps core entities to **Zoho CRM Standard Modules (`Leads`, `Contacts`, `Accounts`, `Deals`)** and leverages **Subforms (Line-Item Grid Tables inside Contacts)**.

> [!IMPORTANT]
> **Key Architectural Mandate Preserved**: Student academic history, roll numbers, daily attendance, exam scorecards, and fee payment ledgers are stored inside dedicated **Subforms** within the `Contacts` (Student Profile) layout. This ensures complete historical preservation across academic years while operating 100% within Zoho CRM Free tier limits!

---

## Entity & Subform Mapping Model

```mermaid
erDiagram
  LEADS ||--o| CONTACTS_STUDENTS : "confirms into"
  CONTACTS_STUDENTS ||--o{ SUBFORM_ACADEMIC_HISTORY : "contains yearly subform"
  CONTACTS_STUDENTS ||--o{ SUBFORM_ATTENDANCE : "contains daily subform"
  CONTACTS_STUDENTS ||--o{ SUBFORM_EXAM_MARKS : "contains marksheets subform"
  DEALS_FEE_STRUCTURES ||--o{ SUBFORM_PAYMENTS : "contains payment subform"

  LEADS {
    string id PK
    string Lead_Status "New Enquiry / Confirmed"
    string First_Name
    string Last_Name
    string Parent_Name
    string Parent_Email
    string Parent_Phone
    string Applying_Class
  }

  CONTACTS_STUDENTS {
    string id PK "Zoho Contact ID"
    string Student_ID PK "STU-YYYY-XXXX"
    string First_Name
    string Last_Name
    string Email
    string Parent_Name
    string Parent_Email
    string Parent_Phone
    decimal Overall_Attendance_Percentage
    decimal Cumulative_Academic_Average
    string At_Risk_Status "Normal / At Risk"
  }

  SUBFORM_ACADEMIC_HISTORY {
    string Academic_Year "2025-2026 / 2026-2027"
    string Class "Grade 10"
    string Section "Section A"
    string Roll_Number "R-2026-0042"
    string Promotion_Status "Active / Promoted"
  }

  SUBFORM_ATTENDANCE {
    date Attendance_Date
    string Status "Present / Absent / Late"
    string Remarks
  }

  SUBFORM_EXAM_MARKS {
    string Exam_Name "Mid-Term 2026"
    string Subject "Mathematics"
    decimal Marks_Obtained
    decimal Max_Marks
    decimal Percentage
    string Grade "A+ / A / B / C / D / F"
    string Result_Status "Pass / Fail"
  }

  DEALS_FEE_STRUCTURES {
    string id PK
    string Deal_Name "Fee Structure - 2026"
    lookup Contact_Name FK "Student Lookup"
    decimal Total_Fee
    decimal Amount_Collected
    decimal Outstanding_Amount
    string Payment_Status "Paid / Partial / Unpaid / Overdue"
  }

  SUBFORM_PAYMENTS {
    date Payment_Date
    decimal Amount_Paid
    string Payment_Method "Online / Cash / Check"
    string Receipt_Number
  }
```

---

## Detailed Data Dictionary for Standard Modules & Subforms

### 1. Leads Module (Admissions)
- **Role**: Captures enquiries originating from Webforms.
- **Fields**: `Lead Status`, `Lead Source`, `First Name`, `Last Name`, `Date of Birth`, `Gender`, `Parent Name`, `Parent Email`, `Parent Phone`, `Applying Class`, `Academic Year`.

### 2. Contacts Module (Students & Parents Master)
- **Role**: Single source of truth for Student Identity & Parent Contacts.
- **Custom Profile Fields**:
  - `Student ID` (Single Line, Unique Auto-Num `STU-YYYY-XXXX`)
  - `Parent Name`, `Parent Email`, `Parent Phone`
  - `Overall Attendance Percentage` (Decimal)
  - `Cumulative Academic Average` (Decimal)
  - `At Risk Status` (Picklist: `Normal`, `At Risk`)
- **Subform 1: `Academic History Subform`**:
  - Columns: `Academic Year`, `Class`, `Section`, `Roll Number`, `Promotion Status`, `Enrollment Date`.
- **Subform 2: `Attendance History Subform`**:
  - Columns: `Attendance Date`, `Status` (`Present`, `Absent`, `Late`), `Remarks`.
- **Subform 3: `Exam Marks Subform`**:
  - Columns: `Exam Name`, `Subject`, `Marks Obtained`, `Max Marks`, `Percentage`, `Grade`, `Result Status`.

### 3. Deals Module (Fee Structures & Installment Ledgers)
- **Role**: Manages student fee liabilities and payments.
- **Fields**: `Contact Name` (Lookup → Contacts), `Fee Type`, `Total Fee`, `Amount Collected`, `Outstanding Amount`, `Due Date`, `Payment Status` (`Paid`, `Partial`, `Unpaid`, `Overdue`).
- **Subform: `Payment Installments Subform`**:
  - Columns: `Payment Date`, `Amount Paid`, `Payment Method`, `Receipt Number`.
