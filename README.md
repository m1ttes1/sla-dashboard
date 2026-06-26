# SLA Compliance Dashboard — Power BI

[![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com)
[![DAX](https://img.shields.io/badge/DAX-F2C811?style=flat-square&logoColor=black)]()
[![Power Query](https://img.shields.io/badge/Power%20Query-2D7F58?style=flat-square&logoColor=white)]()

Power BI dashboard tracking SLA compliance and ticket recurrence rates across industrial clients at Wevy.

> **Note:** The `.pbix` source file is not public (contains client data). This repository documents the methodology, data model, and KPI definitions. An interactive demo is available at [vmittestainer.github.io](https://vmittestainer.github.io).

## Problem

Support teams at Wevy managed SLA compliance manually through weekly Excel exports from the ticketing system. No real-time visibility into breach rates or recurrence patterns across 23+ industrial clients.

## Solution

Connected Power BI directly to Zabbix data exports and ERP tables. Built a star schema model with automated daily refresh and Power Automate alerts for SLA breaches.

## Results

| Metric | Before | After |
|--------|--------|-------|
| SLA breach response time | ~4 hours (manual check) | <1 hour (automated alert) |
| Report generation | 3 hours/week manual | Self-serve, real-time |
| Recurrence visibility | None | Tracked per client/category |

**40% faster** SLA breach response. 100% of client SLA reports migrated from manual Excel to self-serve dashboard.

## Data Model

Star schema — see [`docs/architecture.md`](docs/architecture.md)

| Table | Type | ~Rows |
|-------|------|-------|
| `fct_tickets` | Fact | 50K/month |
| `dim_client` | Dimension | 23 |
| `dim_category` | Dimension | 87 |
| `dim_calendar` | Dimension | Date table |

## KPIs

See [`docs/kpi-definitions.md`](docs/kpi-definitions.md) for DAX formulas and business definitions.

| KPI | Definition |
|-----|------------|
| SLA Compliance Rate | % tickets closed within SLA target |
| Ticket Recurrence Rate | % same client+category reopened within 30 days |
| MTTR | Average business hours from open to close |

## Stack

`Power BI` · `DAX` · `Power Query M` · `Zabbix` · `SQL Server` · `Power Automate`

## Demo

Interactive demo at [vmittestainer.github.io](https://vmittestainer.github.io) — Projects section → SLA Dashboard.
