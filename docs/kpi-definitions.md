# KPI Definitions

## 1. SLA Compliance Rate

```dax
SLA Compliance Rate =
DIVIDE(
    COUNTROWS(
        FILTER(fct_tickets, NOT fct_tickets[sla_breached])
    ),
    COUNTROWS(fct_tickets),
    BLANK()
)
```

**Definition:** Percentage of tickets closed within the agreed SLA target.

**Business rules:**
- Only counts tickets where `close_date` is not blank (excludes open tickets)
- SLA target varies by tier: Gold = 4h, Silver = 8h, Bronze = 24h (business hours)
- Target: ≥ 95% (Gold), ≥ 90% (Silver), ≥ 85% (Bronze)

**Display:** Percentage, 1 decimal place. Conditional formatting: green ≥ target, red < target.

---

## 2. Ticket Recurrence Rate

```dax
Recurrence Rate =
DIVIDE(
    COUNTROWS(FILTER(fct_tickets, fct_tickets[is_recurrence])),
    COUNTROWS(fct_tickets),
    BLANK()
)
```

**Definition:** Percentage of tickets where the same `client_key + category_key` combination was reopened within 30 calendar days of a prior close.

**Target:** < 15% (alert if recurrence exceeds 20% for any category).

---

## 3. Mean Time to Resolution (MTTR)

```dax
MTTR (Business Hours) =
AVERAGEX(
    FILTER(fct_tickets, fct_tickets[close_date] <> BLANK()),
    fct_tickets[sla_hours_actual]
)
```

**Definition:** Average business hours (Mon–Fri, 08:00–18:00) from ticket open to close.

---

## 4. SLA Breach Rate — Last 30 Days

```dax
SLA Breach Rate 30D =
CALCULATE(
    1 - [SLA Compliance Rate],
    DATESINPERIOD(
        dim_calendar[date],
        LASTDATE(dim_calendar[date]),
        -30,
        DAY
    )
)
```

**Used for:** Trend sparklines — shows if breach rate is improving or worsening.
