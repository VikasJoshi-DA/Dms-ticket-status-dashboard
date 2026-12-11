# DMS Ticket Status Dashboard | Power BI

An interactive Power BI dashboard for monitoring ticket status, resolution performance, SLA achievement, pending workload, ageing, and ticket distribution across teams and locations.

![DMS Ticket Status Dashboard](ticketdashboard.webp)

## Project Overview

The DMS Ticket Status Dashboard provides a consolidated view of operational support tickets. It helps users monitor overall ticket volume, compare resolved and pending tickets, review SLA performance, identify common application issues, and understand where unresolved workload is concentrated.

## Dashboard Highlights

- **KPI cards:** Total Tickets, Closed/Resolved, Pending/Open Tickets, SLA Achieved %, and SLA Violated %.
- **Interactive filters:** Distributor Name, Sales Office, Year, Month, and Day.
- **Last Record Date:** Displays the latest date available in the report.
- **Monthly ticket trend:** Compares Open/Pending and Resolved/Closed tickets month by month.
- **Ticket status breakdown:** Shows Closed and Resolved ticket counts.
- **Application sub-category analysis:** Highlights categories such as Tally Sync Issue, Purchase Invoice Integration, Reinstallation, Data Mismatch, and Busy Sync Issue.
- **Priority analysis:** Shows the distribution of resolved tickets by priority.
- **Open-ticket ageing:** Displays the ageing distribution of pending tickets.
- **Agent and status analysis:** Compares ticket counts by agent and status group.
- **Unresolved-ticket status:** Breaks down pending tickets by status.
- **Location analysis:** Shows ticket volume by state and a map-based view.

## Key Metrics

| Metric | Meaning |
|---|---|
| Total Tickets | Total tickets in the current filter selection |
| Closed/Resolved | Tickets marked as closed or resolved |
| Pending/Open Tickets | Tickets that are still pending or open |
| SLA Achieved % | Percentage of applicable tickets that met the SLA |
| SLA Violated % | Percentage of applicable tickets that did not meet the SLA |
| Last Record Date | Latest ticket record date available in the report |

The values shown in the screenshot are a snapshot and may change when the underlying data or filters are updated.

## Tools and Skills

- Microsoft Power BI
- Power Query for data preparation and transformation
- DAX for measures and KPI calculations
- Data visualization and dashboard design
- Interactive slicers, charts, and map visuals

## How to Use

1. Open the Power BI report (`.pbix`) in Microsoft Power BI Desktop.
2. Refresh the data if the source files or database connection are available.
3. Use the Distributor Name, Sales Office, Year, Month, and Day slicers to filter the report.
4. Review the KPI cards for the overall ticket position.
5. Explore the monthly trend, status, category, priority, ageing, agent, and location visuals.

## Repository Structure

```text
DMS-Ticket-Status-Dashboard/
├── README.md
├── ABOUT_PROJECT.txt
├── ticketdashboard.webp
└── DMS_Ticket_Status_Dashboard.pbix   # Add your Power BI file here
```

## Business Value

This dashboard helps operations teams monitor ticket backlog and resolution progress, track SLA performance, identify recurring application and synchronization issues, review pending tickets, and prioritize follow-ups using a consolidated reporting view.

## Notes

- The screenshot is included as a visual preview.
- Add your `.pbix` file and only the supporting data/documentation you are permitted to share.
- Do not upload confidential customer, distributor, employee, or company data. Use anonymized or sample data where necessary.
- Update the repository and PBIX filenames to match your actual files.

## Author

**Vikas Joshi**  
Data Analyst | Power BI | SQL | Excel
