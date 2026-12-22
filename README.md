# 🎓 Student Performance Dashboard
 
**Academic and behavioral insights in one interactive Power BI report**
 
## 📌 Overview
 
This dashboard brings together student scores, attendance and behavior data so that teachers and school leaders can monitor performance, compare classes and subjects, and identify students who may need support.
 
## 🎯 Objectives
 
- Track overall student strength, average score and average attendance
- Compare academic performance across subjects and classes
- Understand the distribution of behavior types
- Follow behavior records across terms
- Drill into individual student details
 
## 📊 Dashboard Features
 
| Visual | What it shows |
|---|---|
| KPI cards | Total students, average score, average attendance |
| Bar chart | Average score by subject, with drill-down to class |
| Donut chart | Behavior count by behavior type |
| Line chart | Behavior records by term |
| Detail table | Student ID, name, gender, class and total score |
| Slicers | Term, Class, Section, Subject |
| Tooltip page | Matrix by class, student, subject, behavior type and gender |
 
The report also includes a mobile layout.
 
## 🗂️ Data Model
 
| Table | Fields used in the report |
|---|---|
| Students | StudentID, Name, Gender, Class, Section |
| Scores | Subject, Term, Score |
| Attendance | Source of the average attendance measure |
| Behavior | BehaviorType |
 
**Key measures:** `TOTAL STUDENT`, `Average Score`, `Average Attendance`, `Behavior Count`
 
## 🛠️ Tools Used
 
- **Power BI Desktop** for data modeling and visualization
- **DAX** for measures
- **CSV files** as the data source
 
## 🚀 Getting Started
 
1. Clone or download this repository.
2. Open `Student_Performance_Dashboard.pbix` in a recent version of Power BI Desktop.
3. Use the slicers to filter by term, class, section or subject.
4. If you refresh the data, update the CSV file paths under **Transform data → Data source settings**.
 
## 🔮 Future Enhancements
 
- Add an at-risk student indicator based on score and attendance
- Show the relationship between attendance and scores
- Add term-over-term score comparison
 
## 👤 Author
 
**Your Name**
kush kumar (13580)
 
