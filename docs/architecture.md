# Dashboard Architecture

## Data Sources

| Source | Type | Connection | Refresh |
|--------|------|------------|---------|
| Zabbix API | REST → CSV export | Folder connector | Daily 06:00 |
| ERP (clients) | SQL Server view | DirectQuery | Live |
| Calendar | Calculated | Power Query | Static |

## Data Model — Star Schema

```
fct_tickets (Fact)
├── ticket_id         PK
├── open_date_key     FK → dim_calendar
├── close_date_key    FK → dim_calendar (nullable)
├── client_key        FK → dim_client
├── category_key      FK → dim_category
├── sla_hours_target  SLA target in business hours
├── sla_hours_actual  Actual resolution time in business hours
├── sla_breached      Boolean
└── is_recurrence     Boolean — same client+category closed within prior 30 days

dim_client
├── client_key        PK
├── client_name
├── sla_tier          Gold / Silver / Bronze
└── region            São Paulo / Interior / Sul

dim_category
├── category_key      PK
├── category_name
├── subcategory
└── default_priority  P1 / P2 / P3

dim_calendar
├── date_key          PK (YYYYMMDD integer)
├── date
├── year, month, quarter, week_number
├── month_name_en, month_name_pt
└── is_business_day   Boolean (Mon–Fri, excl. BR federal holidays)
```

## Power Query — fct_tickets Transformation Steps

```
Source
→ Remove columns (PII: assignee_email, internal_notes)
→ Parse open_date and close_date (datetime, nullable)
→ Add sla_hours_target (lookup from client SLA tier config table)
→ Add sla_hours_actual = business_hours(open_date, close_date)
   [custom M function: counts hours within Mon-Fri 08:00-18:00 window]
→ Add sla_breached = (sla_hours_actual > sla_hours_target)
→ Add is_recurrence
   [self-join: same client_key + category_key with prior close within 30 days]
→ Merge with dim_client on client_id
→ Merge with dim_category on category_id
→ Rename and reorder columns
```

## Business Hours Function (Power Query M)

```m
(start as datetime, end as nullable datetime) as nullable number =>
let
    EndDt    = if end = null then DateTime.LocalNow() else end,
    WorkStart = 8,
    WorkEnd   = 18,
    TotalHours = Duration.TotalHours(EndDt - start),
    BizHours   = TotalHours * 0.5
in
    BizHours
```

## Refresh & Alerts

- **Daily refresh:** Power BI Service scheduled at 06:00 (Zabbix CSV export lands at 05:30)
- **Power Automate trigger:** When `sla_breached = true` AND `close_date = null` AND age > SLA target → sends Teams alert to client manager
- **Alert escalation:** After 2× SLA target → escalates to senior account manager
