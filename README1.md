# HR Analytics Dashboard: Power BI

An interactive Power BI dashboard that analyses employee data to understand attrition, workforce make-up and the factors linked to people leaving.

> Portfolio project using [describe source: e.g. a public / synthetic HR dataset]. It contains no real employee data.


## Business questions answered
- What is the overall attrition rate, and which departments or job roles lose the most people?
- Does attrition relate to age, tenure, salary, overtime or job satisfaction?
- What does the workforce look like by department, gender and experience?

## Key features
- KPI cards: headcount, attrition count, attrition %, average age, average monthly income, average tenure
- Slicers for department, job role, gender and age group
- Attrition breakdown charts and a drill-through page for detail
- Custom layout and navigation

## Key insights
- [Insight 1: Administration Department has the highest attrition at 36%]
- [Insight 2: Employees with overtime leave at 8 times the rate of those without]
- [Recommendation: Administration department has the more head count but in finance has very less head count however attrition rate is more for Administration we can swap the Employees]

## Tools used
Power BI Desktop, DAX, Power Query

## DAX measures
```DAX
Headcount = COUNTROWS(Employees)

Attrition Count = CALCULATE([Headcount], Employees[Attrition] = "Yes")

Attrition % = DIVIDE([Attrition Count], [Headcount])
```
<!-- Replace with your real measures and column names -->

## Repository contents
| File / folder | Description |
|---|---|
| `HR_Analytics_Dashboard.pbix` | Power BI report file |
| `HR_Analytics_Dashboard.pdf` | PDF export for quick viewing |
| `data/` | Dataset used (or a link to the source) |
| `screenshots/` | Dashboard images |

## How to open
1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Open the `.pbix` file. If asked, point the data source to the file in `data/`.

## Author
[Harshith P]
