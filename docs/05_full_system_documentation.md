# Master System Documentation & Submission Manual (Free Plan Optimized)

**Project Title**: School Management System (Zoho CRM Free Tier & Zoho Creator Integration)  
**Submission Contact**: `sagar@it-guy.tech`  
**Date**: August 2026  

---

## 1. Executive Summary & Free Plan Architecture Choice

To deliver a fully functional, production-ready School Management System within **Zoho CRM Free / Standard Plan limits**, the architecture optimizes standard Zoho CRM modules:
- **`Leads`**: Admission Enquiries & Enquiry Follow-up Pipeline.
- **`Contacts`**: Student Master Profile, Parent Details, and **Subforms** (for Academic History, Attendance, and Exam Scorecards).
- **`Deals`**: Fee Structures & Installment Payment Ledgers.
- **`Accounts`**: Classes & Grade Level Records.

> [!NOTE]
> Storing Academic History as a **Subform** inside the `Contacts` (Student) module preserves multi-year promotion records, roll numbers, and class sections without requiring paid custom module upgrades.

---

## 2. Submission Requirements Checklist

| Requirement # | Item | Workspace Deliverable Location | Status |
| :---: | :--- | :--- | :---: |
| **1** | Completed Zoho CRM implementation | Standard Modules (`Leads`, `Contacts`, `Deals`) + Subforms & Deluge scripts in `deluge_scripts/`. | **Complete** |
| **2** | Zoho Creator Parent Application | Parent Portal architecture (`Parent_Email == zoho.loginuserid`), student dashboard, scorecards, fee ledgers. Documented in `docs/02_crm_creator_integration.md`. | **Complete** |
| **3** | Working Zoho CRM Webform | HTML5/CSS3 Admission Webform at `webform/admission_enquiry_form.html`. | **Complete** |
| **4** | Data Structure & Relationships | ER Diagram & Subform mapping in `docs/01_er_and_data_structure.md`. | **Complete** |
| **5** | CRM–Creator Integration | Integration architecture, parent auth security, live API sync in `docs/02_crm_creator_integration.md`. | **Complete** |
| **6** | Implemented Additional Feature | **Automated Early Warning & Performance Risk Alert System** in `docs/03_additional_feature_doc.md` and `deluge_scripts/05_early_warning_risk_alert_system.ds`. | **Complete** |

---

## 3. Deluge Automation Repository (Free Plan Compatible)

1. **`deluge_scripts/01_lead_conversion_and_student_creation.ds`**: Converts confirmed Leads to Contacts (Students) and initializes Academic History Subform.
2. **`deluge_scripts/02_daily_attendance_validator_aggregator.ds`**: Validates Attendance Subform rows and updates overall attendance %.
3. **`deluge_scripts/03_exam_marks_validation_calculator.ds`**: Calculates percentage, grade, pass/fail, and cumulative average on Exam Marks Subform.
4. **`deluge_scripts/04_fee_structure_payment_sync.ds`**: Computes outstanding fee balance and payment status in Deals module.
5. **`deluge_scripts/05_early_warning_risk_alert_system.ds`**: Automated Early Warning engine.

---

## 4. Admission Webform

Location: [`webform/admission_enquiry_form.html`](file:///Users/yuvasri/Documents/zoho/webform/admission_enquiry_form.html).
Submits directly to Zoho CRM `Leads` via WebToLeadForm hidden fields.

---

## 5. Creator Integration Strategy

- **Security Rule**: `Parent_Email == zoho.loginuserid`.
- **Sync**: Direct live CRM API search (`zoho.crm.searchRecords`) to render child profile, attendance calendar, exam report cards, and fee ledgers.
