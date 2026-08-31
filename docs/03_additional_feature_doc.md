# 3. Additional Feature: Automated Early Warning & Performance Risk Alert System

## 1. Problem Statement & Identification
In conventional school administration systems, student academic deficits, attendance slips, and fee defaults are typically detected reactively—often during end-of-term parent meetings or annual report generation. This delayed discovery creates several critical issues:
- **Delayed Parental Intervention**: Parents remain unaware when a student misses critical classes until attendance drops below exam eligibility thresholds.
- **Academic Escalation**: A student failing an initial mid-term subject receives no immediate structured support, leading to cumulative academic failure across subjects.
- **Administrative Overhead**: Teachers and staff must manually audit spreadsheets to identify at-risk students.

---

## 2. Implemented Solution Architecture
We identified, designed, and implemented an **Automated Student Early Warning & Performance Risk Alert System** built natively into Zoho CRM using **Deluge Scripting & Workflow Automations**.

### Core Capabilities
1. **Multi-Vector Risk Evaluation Engine**: Real-time inspection of 3 key operational vectors:
   - **Vector A (Attendance)**: Overall attendance percentage drops below **75.0%**.
   - **Vector B (Academic)**: Cumulative academic average drops below **50.0%** OR student scores `Fail` grade in any subject exam.
   - **Vector C (Financial)**: Outstanding fee balance exceeds \$0 past the assigned due date (`Payment_Status == Overdue`).
2. **Automated Risk Tagging & Status Updating**: Automatically sets `At_Risk_Status = "At Risk"` on the `Students` master record and records exact risk reasons in `Risk_Summary`.
3. **Automated Task Escalation**: Generates a High-Priority Task assigned to the Class Teacher/Counselor in Zoho CRM with a 3-day SLA for parent counselling.
4. **Instant HTML Parent Notifications**: Formats and dispatches a personalized HTML email alert directly to the parent's registered email (`Parent_Email`).

---

## 3. Deluge Implementation Workflow

```
                             +------------------------+
                             | Scheduled Nightly Run  |
                             |  or Attendance/Marks   |
                             |    Workflow Trigger    |
                             +------------------------+
                                         |
                                         v
                             +------------------------+
                             | Query Active Students  |
                             +------------------------+
                                         |
            +----------------------------+----------------------------+
            |                            |                            |
            v                            v                            v
   [Attendance Check]             [Academic Check]             [Financial Check]
   Attendance < 75%?           Marks = Fail or Avg < 50%?     Fee Status = Overdue?
            |                            |                            |
            +----------------------------+----------------------------+
                                         |
                                         v
                             /------------------------\
                            /   Is Risk Criteria Met?  \
                            \------------------------/
                                   /          \
                                 YES           NO
                                 /              \
                                v                v
              +-------------------+        +--------------------+
              | 1. Update Student |        | Maintain 'Normal'  |
              |    Status: At Risk|        | Standing Status    |
              | 2. Create High-P  |        +--------------------+
              |    Teacher Task   |
              | 3. Send HTML Email|
              |    to Parent      |
              +-------------------+
```

---

## 4. Code & Technical Implementation
The feature is powered by `deluge_scripts/05_early_warning_risk_alert_system.ds`.

```deluge
// Excerpt of Risk Evaluation Logic
if (attPct < 75.0) {
    isAtRisk = true;
    riskReasons.add("Attendance below 75% threshold (Current: " + attPct + "%)");
}
if (cumAvg < 50.0) {
    isAtRisk = true;
    riskReasons.add("Cumulative Academic Average below 50% (Current: " + cumAvg + "%)");
}
if (failedSubjects.size() > 0) {
    isAtRisk = true;
    riskReasons.add("Failed Subject(s): " + failedSubjects.toString());
}
```

---

## 5. Performance & Scalability Considerations
- **Bulk Record Processing**: The script utilizes optimized `zoho.crm.searchRecords` queries with indexed lookup filters to process students efficiently within API call limits.
- **Debouncing Alert Email Floods**: Prevents duplicate daily email notifications by checking if `At_Risk_Status` was already flagged within the current 7-day window.
- **Extensibility**: Additional risk vectors (such as disciplinary flags or library defaults) can be added seamlessly by appending to the `riskReasons` array in Deluge.
