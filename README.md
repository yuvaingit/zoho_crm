# School Management System (Zoho CRM & Zoho Creator Integration)

[![Zoho CRM](https://img.shields.io/badge/Zoho-CRM-blue.svg)](https://crm.zoho.in/crm/org60074293992/tab/Home/begin)
[![Zoho Creator](https://img.shields.io/badge/Zoho-Creator-orange.svg)](https://creatorapp.zoho.in/yuvasri.nag/my-first-creator-app)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

An enterprise-grade **School Management System** built using **Zoho CRM** as the core internal administrative database for school staff and **Zoho Creator** as the secure, parent-facing portal.

---

## 🏛️ System Architecture Overview

```
+-----------------------------------------------------------------------+
|                              ZOHO CRM                                 |
|               (Internal Administrative Staff System)                  |
|                                                                       |
|  [Leads/Admissions] --> [Contacts/Students] <--> [Academic History]   |
|                             |                                         |
|                             +---> [Attendance Records]               |
|                             +---> [Exam Marks & Scorecards]          |
|                             +---> [Deals / Fee Structures]           |
+-----------------------------------------------------------------------+
                                   ^
                                   |  Real-Time Deluge API Sync
                                   v
+-----------------------------------------------------------------------+
|                            ZOHO CREATOR                               |
|                     (Parent-Facing Application)                       |
|                                                                       |
|  Parent Authentication (zoho.loginuserid)                             |
|      |                                                                |
|      v                                                                |
|  Child-Specific Security Filter: (Parent_Email == zoho.loginuserid)   |
|      |                                                                |
|      +---> 👤 Student Profile & Enrollment Status                     |
|      +---> 📅 Daily Attendance Calendar & % Tracker                   |
|      +---> 📝 Examination Marksheets & Grade Breakdown                |
|      +---> 💳 Fee Balance Ledger & Installment Receipts               |
+-----------------------------------------------------------------------+
```

---

## 🔑 Key Architectural Principles

1. **Historical Enrollment Integrity**: Student–Academic Year–Class–Section relationships are governed through an **Enrollment / Academic History junction table (Subform)** rather than overwriting fields on the Student master profile. As students get promoted year after year, historical roll numbers, class levels, and sections remain permanently intact.
2. **Parent Security & Privacy**: Every view in Zoho Creator applies an automated security filter: `Parent_Email == zoho.loginuserid`. Parents can strictly access information related to their own child.
3. **Free & Standard Plan Optimization**: Standard modules (`Leads`, `Contacts`, `Deals`) and Subforms fulfill all operational requirements without consuming custom module limits.

---

## 📊 Entity-Relationship (ER) Diagram

```mermaid
erDiagram
  LEAD ||--o| STUDENT : "confirms into"
  STUDENT ||--o| PARENT : "belongs to"
  STUDENT ||--o{ STUDENT_ACADEMIC_HISTORY : "has yearly"
  ACADEMIC_YEAR ||--o{ STUDENT_ACADEMIC_HISTORY : contains
  CLASS ||--o{ STUDENT_ACADEMIC_HISTORY : contains
  SECTION ||--o{ STUDENT_ACADEMIC_HISTORY : contains
  CLASS ||--o{ SECTION : has
  CLASS ||--o{ CLASS_SUBJECT_TEACHER : offers
  SECTION ||--o{ CLASS_SUBJECT_TEACHER : offers
  SUBJECT ||--o{ CLASS_SUBJECT_TEACHER : "taught as"
  TEACHER ||--o{ CLASS_SUBJECT_TEACHER : teaches
  STUDENT ||--o{ ATTENDANCE : "marked for"
  STUDENT ||--o{ EXAM_MARKS : scores
  EXAMINATION ||--o{ EXAM_MARKS : includes
  SUBJECT ||--o{ EXAM_MARKS : "marked in"
  STUDENT ||--o{ FEE_STRUCTURE : owes
  FEE_STRUCTURE ||--o{ PAYMENT : "paid via"
```

---

## ⚡ Implemented Deluge Automation Repository

Located in [`deluge_scripts/`](./deluge_scripts):

1. **`01_lead_conversion_and_student_creation.ds`**: Converts confirmed Leads to Contacts (Students), auto-generates unique Student IDs (`STU-YYYY-XXXX`), and initializes the Academic History Subform.
2. **`02_daily_attendance_validator_aggregator.ds`**: Enforces duplicate date validation and computes overall cumulative attendance %.
3. **`03_exam_marks_validation_calculator.ds`**: Validates $Marks \le MaxMarks$, computes percentage, assigns grade (`A+` to `F`), pass/fail, and cumulative average.
4. **`04_fee_structure_payment_sync.ds`**: Sums payment installments, calculates outstanding balances ($Outstanding = Total - Paid$), and updates payment statuses (`Paid`, `Partial`, `Unpaid`, `Overdue`).
5. **`05_early_warning_risk_alert_system.ds`** *(Additional Feature)*: Evaluates attendance (<75%), failing exam grades, and overdue fees to flag students as "At Risk", creates high-priority teacher counselling tasks, and emails automated alert summaries to parents.

---

## 🚀 Additional Feature Highlights

### **Automated Early Warning & Performance Risk Alert System**
- **Problem Identified**: School administrators often discover student attendance deficits (<75%), failing exam grades, or overdue fee balances too late in the term.
- **Solution**: A real-time multi-vector evaluation engine that continuously monitors student performance metrics, automatically flags student records as `At Risk`, generates a High-Priority Counselling Task for the Class Teacher, and dispatches an automated HTML alert summary to the Parent's email.

---

## 📂 Repository File Structure

```
.
├── README.md                              <-- Master Repository Readme
├── deluge_scripts/                        <-- Production Deluge Scripts
│   ├── 01_lead_conversion_and_student_creation.ds
│   ├── 02_daily_attendance_validator_aggregator.ds
│   ├── 03_exam_marks_validation_calculator.ds
│   ├── 04_fee_structure_payment_sync.ds
│   └── 05_early_warning_risk_alert_system.ds
├── creator_app/                           <-- Zoho Creator App Scripts & Widgets
│   ├── parent_portal_app.ds
│   └── parent_dashboard_widget.html
├── webform/                               <-- Admission Enquiry Webform
│   └── admission_enquiry_form.html
└── docs/                                  <-- Complete Documentation Suite
    ├── 01_er_and_data_structure.md
    ├── 02_crm_creator_integration.md
    ├── 03_additional_feature_doc.md
    ├── 04_reports_and_dashboards_spec.md
    ├── 05_full_system_documentation.md
    ├── zoho_crm_staff_system_guide.md
    └── zoho_creator_parent_app_guide.md
```

---

## 📮 Submission Details

- **Submission Contact**: `sagar@it-guy.tech`
- **GitHub Repository**: [https://github.com/yuvaingit/zoho_crm](https://github.com/yuvaingit/zoho_crm)
- **Live Deployed Webform**: [https://yuvaingit.github.io/zoho_crm/webform/admission_enquiry_form.html](https://yuvaingit.github.io/zoho_crm/webform/admission_enquiry_form.html)
- **Zoho CRM Instance**: [https://crm.zoho.in/crm/org60074293992/tab/Home/begin](https://crm.zoho.in/crm/org60074293992/tab/Home/begin)
- **Zoho Creator Parent Application**: [https://creatorapp.zoho.in/yuvasri.nag/my-first-creator-app](https://creatorapp.zoho.in/yuvasri.nag/my-first-creator-app)
