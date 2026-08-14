# Azure Security Monitoring Dashboard

A visual SOC dashboard mockup for monitoring Azure AD / Azure environments — designed the way a Sentinel-style triage view actually looks, combining KPI cards, severity breakdown, sign-in trend analysis, and an incident queue mapped to MITRE ATT&CK techniques.

![Azure Security Dashboard](dashboard-mockups/azure_soc_dashboard.svg)

## Two views included

1. **`azure_soc_dashboard.svg`** — the daily analyst triage view (above): KPIs, severity breakdown, sign-in trend, open incidents table
2. **`executive_summary_view.svg`** — a weekly leadership-facing view: security posture score, incident trend, MTTR, top categories, and a control coverage checklist

![Executive Summary View](dashboard-mockups/executive_summary_view.svg)

The two together demonstrate that different audiences need different views of the same underlying data — an analyst needs incident-level detail, leadership needs trend and posture at a glance.

## Why this project

Most portfolio projects show *queries*; this one shows what an analyst actually looks at during a shift — the triage surface where alerts get prioritized. It demonstrates dashboard design thinking (what to show, how to prioritize visually, what belongs "above the fold") on top of the Azure specialization already reflected in this portfolio's certifications (AZ-900, SC-300, AZ-104).

## What the dashboard shows

- **KPI row:** Total alerts, critical incidents, risky sign-ins, MFA failures — the four numbers a SOC lead checks first each shift
- **Alerts by Severity:** Quick visual triage priority (Critical → Low)
- **Sign-in Trend (7 day):** Successful vs. failed sign-ins, with the failed-sign-in trend line flagged when it rises — a leading indicator of a brute-force/spray campaign in progress (see [`splunk-detection-rules/01_brute_force_password_spray.md`](../splunk-detection-rules/detections/01_brute_force_password_spray.md))
- **Top Open Incidents table:** Each incident tagged with its MITRE ATT&CK technique where applicable — directly linking back to the detections in [`attck-splunk-mapping`](../attck-splunk-mapping)

## Data source mapping (how this would be built for real)

| Widget | Real Azure/Splunk source |
|---|---|
| Risky Sign-ins / MFA Failures | Azure AD Identity Protection risk detections |
| Alerts by Severity | Microsoft Sentinel incident queue, or Splunk `notable` events if using ES |
| Sign-in Trend | Azure AD Sign-in logs (`SigninLogs` table in Sentinel / Log Analytics) |
| Incident table | Sentinel Incidents blade, or a Splunk dashboard panel querying the detections in this portfolio |

## Design notes

- Dark theme intentional — matches the actual look of Sentinel/Splunk analyst-facing dashboards (lower eye strain for shift work, and what hiring managers will recognize immediately)
- Color coding is consistent across every project in this portfolio: red = Critical, orange = High, yellow = Medium, green = Low/Contained
- This is a static mockup (SVG), not a live dashboard — the companion note below explains how to make it real

## Making it real
If you have access to an Azure AD tenant and Sentinel or a Splunk instance with the Azure AD Add-on, the panels above map directly to Sentinel workbook tiles or Splunk dashboard XML panels using the queries already documented in [`splunk-detection-rules`](../splunk-detection-rules) and [`attck-splunk-mapping`](../attck-splunk-mapping).

## Repo structure

```
azure-security-dashboard/
├── README.md
└── dashboard-mockups/
    ├── azure_soc_dashboard.svg
    └── executive_summary_view.svg
```

## Disclaimer
All data shown is mock/illustrative for portfolio demonstration purposes.
