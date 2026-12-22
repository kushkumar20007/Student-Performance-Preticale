# Student Performance Dashboard – Academic & Behavioral Insights
 
A Power BI report on academic performance, attendance and behavior across classes, subjects and terms.
 
## Dataset
| File | Columns |
|---|---|
| Students.csv | StudentID, Name, Gender, Class, Section |
| Scores.csv | StudentID, Subject, ExamType, Score, MaxScore, Term |
| Attendance.csv | StudentID, Date, Status, Reason |
| Behavior.csv | StudentID, Date, BehaviorType, Notes |
 
## Build Steps
 
### 1. Load and clean (Power Query)
1. **Get Data → Text/CSV**, load all four files, then **Transform Data**.
2. Use first row as headers. Apply **Trim** and **Clean** to text columns.
3. Data types: StudentID, Class, Section, Term = Text; Score, MaxScore = Decimal; Date = Date.
4. Nulls: blank Reason → `Not Specified` (if Absent) or `Not Applicable` (if Present); blank Notes → `No Notes`.
5. Keep a missing Score as null. Replacing it with 0 would wrongly lower averages.
6. Remove duplicate StudentID rows in Students.
 
### 2. Relationships (Model view)
`Students[StudentID]` 1 → * `Scores`, `Attendance`, `Behavior` (single filter direction).
 
### 3. DAX
Calculated column in Scores:
```DAX
Score % = DIVIDE ( Scores[Score], Scores[MaxScore] )
```
Measures:
```DAX
Avg Score % = AVERAGE ( Scores[Score %] )
 
Total Students = DISTINCTCOUNT ( Students[StudentID] )
 
Attendance % =
DIVIDE (
    CALCULATE ( COUNTROWS ( Attendance ), Attendance[Status] = "Present" ),
    COUNTROWS ( Attendance )
)
 
Behavior Count = COUNTROWS ( Behavior )
 
Performance Category =
VAR p = [Avg Score %]
RETURN
    SWITCH ( TRUE (),
        ISBLANK ( p ), BLANK (),
        p >= 0.75, "High",
        p >= 0.50, "Medium",
        "Low"
    )
 
Score Color =
VAR p = [Avg Score %]
RETURN
    SWITCH ( TRUE (),
        ISBLANK ( p ), BLANK (),
        p > 0.8, "#C6EFCE",
        p < 0.4, "#FFC7CE"
    )
```
Format `Score %`, `Avg Score %` and `Attendance %` as percentage.
High/Low cut-offs (75% and 50%) are assumptions; change them if your exam specifies others.
"Average Score per Subject" = `Avg Score %` with Subject on the axis.
 
### 4. Report pages
 
**Page 1: Academic**
| Visual | Fields |
|---|---|
| 3 Cards | Total Students, Attendance %, Avg Score % |
| Clustered bar chart | Y-axis: Subject, X-axis: Avg Score %, Legend: Class |
| Line chart | X-axis: Term, Y-axis: Avg Score % |
| Table | Name, Class, Section, Avg Score %, Performance Category |
| Slicers | Class, Section, Subject, Term |
 
Table color: Avg Score % → **Conditional formatting → Background color → Format style: Field value → Score Color**.
 
**Page 2: Behavioral**
| Visual | Fields |
|---|---|
| Donut chart | Legend: BehaviorType, Values: Behavior Count |
| Cards | Attendance %, Behavior Count |
| Bar chart | Class by Attendance % |
| Slicers | Class, Section |
 
Subject and Term exist only in Scores, so they do not filter attendance or behavior.
 
### 5. Interactivity
- **Drillthrough:** new page "Student Profile"; drag `Students[Name]` into the Drillthrough well. Add cards (Avg Score %, Attendance %, Performance Category), a subject bar chart and a behavior table.
- **Tooltip:** new page, set page type to **Tooltip**; add Attendance % and a small Term line chart. On the main bar chart, choose this page under **Format → Tooltip**.
- **Bookmarks:** place both views' visuals on one page in two groups (or keep two pages). With groups: show one, hide the other in **Selection pane**, add bookmark "Academic" (Data unchecked); repeat for "Behavioral". Add two buttons with **Action → Bookmark**. With two pages: use **Insert → Buttons → Navigator → Page navigator**, but use bookmarks if the examiner requires them.
 
### 6. Mobile layout (optional)
**View → Mobile layout**: drag cards on top, then charts, then the table.
 
## Insights
_Fill in after building, using your own numbers:_
- Strongest and weakest subject: …
- Term-wise trend: …
- Class with lowest attendance: …
- Most common behavior type: …
- Number of students in the Low category: …
 
## Files
- `StudentPerformance.pbix` – Power BI report
- `README.md` – this document
 
## Tools
Power BI Desktop, Power Query, DAX
 
