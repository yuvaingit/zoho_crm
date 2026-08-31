# 2. Zoho CRM – Zoho Creator Integration & Parent Portal Architecture

## Executive Overview
The **Parent-Facing Application** is constructed in **Zoho Creator**, while **Zoho CRM** operates as the primary, authoritative backend database managed by school administrators.

To satisfy strict data privacy and child protection standards:
1. Data in Zoho Creator must remain connected and synchronized with Zoho CRM.
2. Parents MUST ONLY access data belonging to their own child/children.
3. Over-duplication of data in Creator is strictly avoided by leveraging **Zoho CRM Integration Fields** and dynamic **Deluge CRM API queries**.

---

## Integration Architecture & Data Flow Diagram

```
+-----------------------------------------------------------------------+
|                              ZOHO CRM                                 |
| (Primary Administrative System - Single Source of Truth for Data)     |
|                                                                       |
|  [Leads] --> [Students] <--> [Student Academic History]              |
|                   |                                                   |
|                   +---------> [Attendance Records]                    |
|                   +---------> [Exam Marks Records]                   |
|                   +---------> [Fee Structures & Payments]             |
+-----------------------------------------------------------------------+
                                 ^
                                 |  Real-Time Deluge API & CRM Integration Fields
                                 v
+-----------------------------------------------------------------------+
|                            ZOHO CREATOR                               |
|                  (Parent Portal - Mobile & Web UI)                    |
|                                                                       |
|  Parent Sign-In (zoho.loginuserid)                                    |
|      |                                                                |
|      v                                                                |
|  Security Criteria Filter: (Parent_Email == zoho.loginuserid)         |
|      |                                                                |
|      +---> Screen 1: Child Profile & Current Enrollment               |
|      +---> Screen 2: Real-time Attendance Calendar & % Tracker        |
|      +---> Screen 3: Examination Scorecards & Grade Trends           |
|      +---> Screen 4: Fee Ledger & Online Payment Receipts             |
+-----------------------------------------------------------------------+
```

---

## Technical Integration Components

### 1. Parent Identification & Authentication Security Pattern
When a parent accesses the Zoho Creator Portal:
- Creator automatically captures the logged-in user's email via `zoho.loginuserid`.
- Every report, form, and dashboard script applies a non-bypassable Deluge filter criteria:
  ```deluge
  // Dynamic Parent Auth Criteria in Zoho Creator Deluge
  parentEmail = zoho.loginuserid;
  
  // Search CRM for linked Student records
  studentRecords = zoho.crm.searchRecords("Students", "(Parent_Email:equals:" + parentEmail + ")");
  ```
- If a parent has multiple children in the school, a dropdown selection allows switching between their children without violating isolation boundaries for other families.

---

### 2. Synchronization Strategy (Live CRM Query vs. Cache)

To guarantee that changes in Zoho CRM (e.g., daily attendance marked by a teacher at 9:00 AM) are instantly reflected in Creator:

| Data Element | Integration Approach | Rationale |
| :--- | :--- | :--- |
| **Student Profile & Enrollment** | Zoho CRM Integration Fields / Live Query | Ensures current class, section, and roll number are always accurate. |
| **Daily Attendance** | Direct CRM API Search on View Load (`zoho.crm.searchRecords`) | High-frequency data; avoids duplicating thousands of daily attendance rows in Creator. |
| **Exam Marks & Scorecards** | Direct CRM API Fetch (`zoho.crm.searchRecords`) | Guarantees grade accuracy & prevents stale scorecard views. |
| **Fee Structures & Payments** | Direct CRM API Fetch | Prevents financial discrepancies; outstanding balances are computed live. |

---

### 3. Parent Portal Interface Layout Specs (Zoho Creator)

#### Page 1: Student Dashboard & Profile
- **Header Widget**: Student Name, Photo/Avatar, Unique Student ID (`STU-YYYY-XXXX`).
- **Current Academic Badge**: Class 10 - Section A (fetched from latest `Student_Academic_History` record).
- **At-Risk Indicator**: Visual badge showing "Good Standing" or "Attention Required" (syncs with CRM `At_Risk_Status`).

#### Page 2: Attendance Tracker
- **Top Summary Metric**: Overall Attendance Percentage Gauge (e.g., 92.5%).
- **Interactive Calendar / Table**: Displays date-by-date attendance status (`Present`, `Absent`, `Late`) with color coding (Green / Red / Yellow).

#### Page 3: Examination Scorecards
- **Term Selector**: Dropdown to select Examination (e.g., Mid-Term 2026, Annual Exam 2026).
- **Marks Table**: Subject Name, Marks Obtained, Max Marks, Percentage, Grade, and Result Status (`Pass`/`Fail`).
- **Performance Chart**: Bar chart illustrating performance per subject against class average.

#### Page 4: Fee Ledger & Payment Receipts
- **Summary Cards**: Total Fee, Amount Collected, Outstanding Balance, Payment Status (`Paid`, `Partial`, `Overdue`).
- **Payment History Table**: Transaction Date, Payment Method, Receipt Number, Amount Paid.

---

## Deluge Integration Function Code Snippet (Creator to CRM)

```deluge
// Deluge Script placed on Creator Dashboard On Load Event
string getParentChildData(string parentUserEmail)
{
    // Query CRM Students module where Parent_Email matches logged-in parent
    responseMap = Map();
    crmStudents = zoho.crm.searchRecords("Students", "(Parent_Email:equals:" + parentUserEmail + ")");
    
    if (crmStudents != null && crmStudents.size() > 0)
    {
        selectedStudent = crmStudents.get(0);
        studentId = selectedStudent.get("id");
        
        // Fetch Attendance
        attList = zoho.crm.searchRecords("Attendance", "(Student_Lookup:equals:" + studentId + ")");
        
        // Fetch Marks
        marksList = zoho.crm.searchRecords("Exam_Marks", "(Student_Lookup:equals:" + studentId + ")");
        
        // Fetch Fees
        feeList = zoho.crm.searchRecords("Fee_Structures", "(Student_Lookup:equals:" + studentId + ")");
        
        responseMap.put("Student", selectedStudent);
        responseMap.put("Attendance", attList);
        responseMap.put("Marks", marksList);
        responseMap.put("Fees", feeList);
    }
    
    return responseMap.toString();
}
```
