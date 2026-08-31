# 4. Reports & Dashboards Specifications (Zoho CRM)

## Executive Summary
School administrators require data-driven visibility into admissions, daily attendance, academic scores, and fee collection. Below are the specifications for 4 custom reports and dashboard cards created in **Zoho CRM Reports & Dashboards**.

---

## Report 1: Admission Pipeline & Lead Conversion Funnel
- **Objective**: Track enquiry conversion rates from webforms to confirmed enrollments.
- **Module Source**: `Leads`
- **Report Type**: Summary Report / Funnel Chart.
- **Grouping**: Grouped by `Lead_Status` (`New Enquiry`, `Follow-up In Progress`, `Admission Confirmed`, `Rejected`) and `Applying_Class_Lookup`.
- **Key Metrics**:
  - Total Enquiries Received.
  - Conversion Rate % = $\left(\frac{\text{Confirmed Leads}}{\text{Total Leads}}\right) \times 100$.
  - Average Days to Confirm Admission.

---

## Report 2: Class-Wise Attendance & Deficit Summary
- **Objective**: Monitor class attendance percentages and identify low-attendance clusters.
- **Module Source**: `Students` joined with `Student_Academic_History` & `Attendance`.
- **Report Type**: Matrix Report / Bar Chart.
- **Grouping**: Grouped by `Class_Lookup`, `Section_Lookup`, and `At_Risk_Status`.
- **Key Metrics**:
  - Average Attendance % per Class.
  - Number of At-Risk Students (<75% attendance).
  - Total Absences in the current month.

---

## Report 3: Exam Performance & Scorecard Analytics
- **Objective**: Evaluate student performance across subjects, examinations, and grade distributions.
- **Module Source**: `Exam_Marks` joined with `Examinations`, `Students`, and `Subjects`.
- **Report Type**: Summary Report / Stacked Bar Chart.
- **Grouping**: Grouped by `Examination_Lookup` and `Subject_Lookup`.
- **Key Metrics**:
  - Class Subject Average Score.
  - Subject Pass Percentage % = $\left(\frac{\text{Pass Count}}{\text{Total Students}}\right) \times 100$.
  - Top 5 Scorers per Grade Level.
  - List of Failing Students per Subject.

---

## Report 4: Fee Collection & Outstanding Balances Ledger
- **Objective**: Manage cash flow, installment tracking, and fee defaulters.
- **Module Source**: `Fee_Structures` joined with `Payments` and `Students`.
- **Report Type**: Summary Report / Donut Chart & Table.
- **Grouping**: Grouped by `Payment_Status` (`Paid`, `Partial`, `Unpaid`, `Overdue`) and `Academic_Year_Lookup`.
- **Key Metrics**:
  - Total Expected Fee Revenue.
  - Total Amount Collected to Date.
  - Total Outstanding Balance.
  - Defaulter List sorted by highest outstanding balance and days overdue.
