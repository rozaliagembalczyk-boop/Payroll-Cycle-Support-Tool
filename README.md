# Payroll-Cycle-Support-Tool
Excel-based Payroll Cycle Support Tool with dashboards, validations, and audit tracking —  project for HR process automation.

## Project Overview
The **Payroll Cycle Support Tool** is an Excel-based solution designed to streamline payroll processes, employee inquiries, and audit tracking. This tool ensures accurate payroll calculations, monitors employee payroll inquiries, and provides interactive dashboards for management reporting. It demonstrates validation checks, KPI reporting, and audit summarization to support efficient and compliant payroll operations.

---

## Features

- **Payroll Calculation**
  - Calculates base pay, overtime, allowances, gross and net pay for each employee.
  - Applies validation rules to ensure data integrity (e.g., Employee_ID existence, Payroll_Status = READY).

- **Employee Inquiries Management**
  - Logs and tracks employee payroll inquiries.
  - Calculates response time and SLA compliance.
  - Provides actionable summary tables for the payroll team.

- **Audit Tracking**
  - Summarizes payroll changes per month.
  - Identifies most frequently corrected fields.
  - Tracks approval status and pending approvals.

- **Interactive Dashboard**
  - KPI blocks for total payroll cost, overtime, sick days, validation errors, and open inquiries.
  - PivotCharts for payroll costs, overtime trends, and allowance breakdowns.
  - Slicers for dynamic filtering by department or month.

---

## Data Used

- `Monthly_Payroll_Input.xlsx` – employee hours, salaries, overtime, allowances, and payroll status.
- `Employee_Master_Data.xlsx` – employee information including IDs, departments, and job details.
- `Payroll_Inquiries.xlsx` – log of employee payroll questions and team responses.
- `Audit_Log.xlsx` – record of payroll data changes, approvals, and corrections.

---

## Validation Rules

- Employee_ID must exist in `Employee_Master_Data`.
- Payroll_Status must be “READY” for payroll calculation.
- Overtime and allowances formulas verified.
- SLA for inquiries = 3 days; flagged as On Time / Late.

---

## How to Use

1. Open `Payroll_Cycle_Tool.xlsx` in Excel.  
2. Update the **Monthly_Payroll_Input** sheet with the latest data.  
3. Review **Payroll_Inquiries** and **Audit_Log** sheets for pending tasks.  
4. Check the **Dashboard** for KPIs, charts, and slicers.  
5. Export reports for management or audit purposes as needed.

---

## Benefits

- Automates and validates payroll calculations.
- Provides visual, interactive dashboards for HR and payroll teams.
- Supports monthly audits with clear audit summaries.
- Demonstrates professional-level Excel skills and process-driven documentation.

---

## License

This project is for educational purposes. No actual employee data is used.

