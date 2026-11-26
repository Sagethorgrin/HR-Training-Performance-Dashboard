# HR Training & Performance Dashboard (Power BI)

![HR Training & Performance Dashboard](hr_dashboard.png)

### 📌 Project Overview
An interactive Business Intelligence report built in **Power BI Desktop** to evaluate employee training participation, enrollment trends, and assessment performance across organizational departments.

### 🗂️ Data Model & Schema
Designed a relational star-schema model connecting fact and dimension tables via one-to-many (`1:*`) active relationships:
* **`Employees`** (`Employee_ID`, `Employee_Name`, `Department`, `Age`, `HireDate`)
* **`Enrollments`** (`Enrollment_ID`, `Employee_ID`, `Training_ID`, `Enrollment_Date`, `Score`, `Score Category`, `Attendance_Rate`)
* **`Trainings`** (`Training_ID`, module attributes)
* **`Date`** (`Date`, `Month`, calendar hierarchy)

### 📊 Key KPIs & DAX Measures
* **Total Employees (`40`):** Distinct headcount tracked across departments.
* **Training Participation Rate (`100.00%`):** Percentage of active workforce enrolled in training modules.
* **Average Score (`78.59`):** Mean assessment score across all completed enrollments.
* **Highest Score (`99.50`):** Peak individual assessment score achieved.
* **Departmental Score Spread (`Average Score` vs. `Lowest Score`):** Compares departmental averages against minimum scores to flag coaching opportunities.

### 🛠️ Technical Highlights
* **Relational Modeling:** Resolved key mapping between `Employees[Employee_ID]` and `Enrollments[Employee_ID]` to enable accurate cross-filtering across departments.
* **Time-Intelligence & Trend Analysis:** Tracked monthly enrollment volume (`Total Enrollments by Month`) to identify seasonal training peaks.
* **Module & Department Benchmarking:** Analyzed `High Scorers` by `Training_ID` and departmental score distributions using bar and column charts.

### 📂 Repository Files
* `HR_Training_Performance_Dashboard.pbix` – Full Power BI Desktop report file including data model, relationships, DAX measures, and visuals.
* `hr_dashboard.png` – High-resolution preview of the dashboard canvas.
