# HR Analytics Dashboard: Power BI

An interactive Power BI dashboard that analyses employee data to understand attrition, workforce make-up and the factors linked to people leaving.

> Portfolio project using [describe source: e.g. a public / synthetic HR dataset]. It contains no real employee data.

## Preview
![Dashboard overview](screenshots/dashboard_overview.png)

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
<!-- Replace with your real findings, for example: -->
- [Insight 1: e.g. Department X has the highest attrition at N%]
- [Insight 2: e.g. Employees with overtime leave at N times the rate of those without]
- [Recommendation: e.g. review pay bands and overtime in Department X]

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
[Your name] · [LinkedIn link]
