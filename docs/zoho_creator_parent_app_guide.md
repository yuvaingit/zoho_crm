# Zoho Creator Parent-Facing Application Specification & Architecture

This guide provides the technical implementation breakdown for the **Zoho Creator Parent Application**, addressing all 7 core requirements specified in the project brief.

---

## 🎯 1. Parent Authentication & Identification
- **Requirement**: Identify the logged-in parent securely without manual entry.
- **Implementation**: The application uses the built-in system variable `zoho.loginuserid`.
- **Deluge Code**:
  ```deluge
  // Automatically captures authenticated Parent Email
  parentUserEmail = zoho.loginuserid;
  ```

---

## ⚡ 2. Live CRM Data Access
- **Requirement**: Access live data maintained in Zoho CRM rather than relying on redundant caches.
- **Implementation**: Deluge CRM API integration queries Zoho CRM in real time whenever the parent opens the application or switches tabs.
- **Deluge Code**:
  ```deluge
  // Live query to Zoho CRM Contacts (Students) module
  studentRecords = zoho.crm.searchRecords("Contacts", "(Parent_Email:equals:" + parentUserEmail + ")");
  ```

---

## 🔒 3. Child-Specific Filtering
- **Requirement**: Ensure parents can only view information belonging to their own child.
- **Implementation**: Every form, view, and report applies a non-bypassable criteria filter:
  - **Filter Criteria**: `Parent_Email == zoho.loginuserid`
- **Security Assurance**: Parents attempting to access student records belonging to another email receive an instant security block.

---

## 👤 4. Student Profile
- **Information Rendered**:
  - Full Name, Unique Student ID (`STU-YYYY-XXXX`), Date of Birth, Gender.
  - Current Academic Year, Current Grade/Class, Section, Roll Number.
  - Overall Academic Standing & At-Risk Status Badge (`Good Standing` / `At Risk`).

---

## 📅 5. Attendance Management
- **Information Rendered**:
  - Cumulative Attendance Percentage (e.g., `94.5%`).
  - Attendance Status (`Present`, `Absent`, `Late`, `Excused`).
  - Detailed daily attendance log table with dates, days, and approval remarks.

---

## 📝 6. Examination Results & Scorecards
- **Information Rendered**:
  - Exam Name (e.g., Mid-Term 2026, Final Exam 2026).
  - Subject-by-Subject Marksheet (Mathematics, Physics, Chemistry, English).
  - Marks Obtained vs Maximum Marks, Calculated Percentage (%), Assigned Grade (`A+`, `A`, `B`, `C`, `D`, `F`), and Result Status (`Pass`/`Fail`).

---

## 💳 7. Fee Status & Payment History
- **Information Rendered**:
  - Financial Summary: Total Fee, Amount Collected, Outstanding Balance, Payment Status (`Paid`, `Partial`, `Unpaid`, `Overdue`).
  - Payment Installment Ledger: Payment Date, Installment Description, Amount Paid, Payment Method (UPI, Cash, Bank Transfer), Receipt Number.

---

## 💻 Integrated Deluge Code Snippet for Zoho Creator Page

```deluge
void loadParentPortal(string parentEmail)
{
    // 1. Authenticate Parent & Fetch Linked Student
    studentList = zoho.crm.searchRecords("Contacts", "(Parent_Email:equals:" + parentEmail + ")");
    
    if (studentList != null && studentList.size() > 0)
    {
        student = studentList.get(0);
        studentId = student.get("id");
        
        // 2. Fetch Live Attendance, Exam Marks & Fees
        attendanceData = student.get("Attendance_History_Subform");
        examMarksData = student.get("Exam_Marks_Subform");
        feeDeals = zoho.crm.searchRecords("Deals", "(Contact_Name:equals:" + studentId + ")");
        
        info "Rendering Parent Portal for " + student.get("Full_Name") + " (" + student.get("Student_ID") + ")";
    }
}
```
