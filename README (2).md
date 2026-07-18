# Student Grade Tracker

This is my Excel final project for the records-office scenario: clean up a messy
student data export, calculate results, and summarize everything for the
principal.

## The scenario

The Raw Data sheet is a 200-student export from an old system. Names have
extra spaces and inconsistent capitalization, the email and class code are
combined fields, and the quiz/exam scores were saved as text instead of
numbers. The Workspace sheet fixes all of that and calculates each student's
results.

## Sheets

- **Dashboard** - all 16 charts in one place, right under the KPI cards:
  the 2 I added (average score by subject, pass vs. fail) plus the 14 pivot
  charts built off the required pivot table (attendance vs. score, grade
  distribution, pass/fail by grade level, midterm/final grade distribution
  by subject, and a few more). The subject summary and overall result
  tables sit below the chart grid.
- **Raw Data** - the original export, unedited
- **Reference Tables** - the teacher lookup table and the grade scale
- **Workspace** - the cleaned data and all of the calculations
- **PivotTable** - the required pivot table (rows = Subject Code, values =
  Average of Average Score and Count of StudentID) - the charts on the
  Dashboard still read their data from here

## What each Workspace column does

- Clean Name - `TRIM` + `PROPER` to fix spacing/capitalization
- Username / Domain - split out of the email address with `LEFT`/`MID`/`FIND`
- Grade Level / Subject Code - split out of the class code (e.g. `09-MATH`)
- Quiz/Midterm/Final scores - converted from text to numbers with `VALUE`
- Total Score / Average Score - `SUM` / `AVERAGE`
- Attendance % - days present divided by total days
- Pass/Fail - pass if the average is 60 or higher
- Letter Grade - `VLOOKUP` against the grade scale table
- Teacher Name - `VLOOKUP` against the teacher table

## Dashboard

The Dashboard sheet is something I added on top of the required pivot
table/chart, as a one-page summary. It pulls everything live from the
Workspace sheet with `COUNTIF`, `COUNTIFS`, and `AVERAGEIF`, so it updates
automatically if the data changes - nothing on it is a typed-in number. It
also has conditional formatting that flags any subject with a pass rate
under 70%.

## Notes

- No formula errors anywhere in the workbook (checked after a full
  recalculation)
- Colors match what was already used in the template - navy headers, cream
  fill for calculated/input cells
- All names and data are made up for the assignment

## File

- `Student_Grade_Tracker_Dashboard.xlsx`
