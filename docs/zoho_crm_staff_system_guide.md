# Zoho CRM Internal School Staff System Specification & Architecture

This document maps all 9 core operational modules required for school staff administration in **Zoho CRM**.

---

## 🎯 1. Leads / Admissions Management
- **Module**: `Leads`
- **Webform**: `webform/admission_enquiry_form.html`
- **Workflow**: Captures prospective student enquiries from webforms or manual walk-ins. Tracks status through `New Enquiry` ➔ `Follow-up In Progress` ➔ `Admission Confirmed` / `Rejected`.
- **Deluge Trigger**: On status change to `Admission Confirmed`, executes `deluge_scripts/01_lead_conversion_and_student_creation.ds` to generate Student ID (`STU-YYYY-XXXX`) and convert Lead into Student profile.

---

## 👤 2. Students Management
- **Module**: `Contacts` (Student Master Profile)
- **Key Fields**: `Student ID` (Unique Key: `STU-YYYY-XXXX`), `First Name`, `Last Name`, `Parent Name`, `Parent Email`, `Parent Phone`, `Overall Attendance Percentage`, `Cumulative Academic Average`, `At Risk Status`.
- **Role**: Single authoritative source of student identity across all academic years.

---

## 🏫 3. Academic Master Data
- **Modules / Picklists**: `Classes` (Grade 1 to 12), `Sections` (Section A, B, C), `Subjects` (Mathematics, Science, English, etc.), `Teachers` (Faculty Directory).
- **Role**: Maintains core school curriculum structure and teaching staff directory.

---

## 📜 4. Enrollment & Academic History
- **Implementation**: `Academic_History_Subform` (Junction Table inside `Contacts`).
- **Fields**: `Academic Year`, `Class`, `Section`, `Roll Number`, `Promotion Status`, `Enrollment Date`.
- **Architectural Value**: Preserves multi-year historical grade enrollments and roll numbers permanently when a student is promoted, ensuring zero data overwriting.

---

## 📅 5. Attendance Management
- **Implementation**: `Attendance_History_Subform` inside `Contacts`.
- **Deluge Script**: `deluge_scripts/02_daily_attendance_validator_aggregator.ds`
- **Capabilities**:
  - Prevents duplicate attendance logging for the same student on the same date.
  - Aggregates Present vs Total Days to compute `Overall_Attendance_Percentage`.
  - Automatically flags student status to `At Risk - Low Attendance` if percentage drops below **75%**.

---

## 📝 6. Exams & Marks Management
- **Implementation**: `Exam_Marks_Subform` inside `Contacts`.
- **Deluge Script**: `deluge_scripts/03_exam_marks_validation_calculator.ds`
- **Capabilities**:
  - Enforces validation: $Marks\_Obtained \le Max\_Marks$.
  - Calculates Percentage = $(Marks / MaxMarks) \times 100$.
  - Assigns Letter Grade (`A+`, `A`, `B`, `C`, `D`, `F`) and Result Status (`Pass`/`Fail`).
  - Computes Student Cumulative Academic Average.

---

## 💳 7. Fees & Payments Management
- **Module**: `Deals` (Fee Structures) + `Payment_Installments_Subform`
- **Deluge Script**: `deluge_scripts/04_fee_structure_payment_sync.ds`
- **Capabilities**:
  - Tracks installment payments made across multiple dates.
  - Calculates $Outstanding\_Amount = Total\_Fee - Amount\_Collected$.
  - Automatically updates Payment Status (`Paid`, `Partial`, `Unpaid`, `Overdue`).

---

## ⚡ 8. Workflows & Deluge Validations
- **Script 1**: `deluge_scripts/01_lead_conversion_and_student_creation.ds` (Lead conversion & Student ID generation).
- **Script 2**: `deluge_scripts/02_daily_attendance_validator_aggregator.ds` (Attendance duplicate check & % aggregator).
- **Script 3**: `deluge_scripts/03_exam_marks_validation_calculator.ds` (Marks validation & grade calculator).
- **Script 4**: `deluge_scripts/04_fee_structure_payment_sync.ds` (Fee outstanding balance calculator).
- **Script 5**: `deluge_scripts/05_early_warning_risk_alert_system.ds` (Automated Early Warning & Risk Alert Engine).

---

## 📊 9. Reports & Dashboards
- Specified in `docs/04_reports_and_dashboards_spec.md`:
  1. **Admission Funnel & Conversion Rate Report**
  2. **Class-Wise Monthly Attendance Breakdown**
  3. **Exam Scorecard & Subject Analytics Dashboard**
  4. **Fee Collection vs Defaulter Balance Ledger**
