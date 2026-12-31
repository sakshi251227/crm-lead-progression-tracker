# crm-lead-progression-tracker
Google Sheets CRM &amp; Lead Progression Tracker with per-lead analytics, 7-day SLA alerts, and AI call-briefing recap.
# 📊 CRM Lead Progression Tracker & Analytics Dashboard

A Google Sheets-based CRM system designed to track exhibition leads from first contact to deal closure, featuring per-lead engagement analytics, 7-day follow-up SLA alerts, and an AI call-briefing recap.

![Progression Tracker Dashboard](assets/dashboard.png)

## ✨ Key Features
- **Company & Contact Lookup (`Progression_Tracker`):** Select any company or contact to view their full profile and chronological conversation history (`SORT` + `FILTER` + `XLOOKUP`).
- **AI Call-Briefing Recap:** Automatically surfaces the latest conversation date, channel, discussion notes, and a ready-to-use call opener.
- **Per-Lead Analytics & 7-Day SLA Alerts:** Tracks total interactions, days since last contact, color-coded SLA status (`On Track`, `Due Soon`, `Overdue`), and a channel breakdown chart.
- **Interactive Canvas View:** Search leads, inspect call briefings, and manage deals across stages visually.
- **Standardized Team Logging (`Interactions_Log` & `Team_Setup`):** Chip-style dropdowns ensure consistent stage, channel, and team member tracking.

![Interactive Canvas View](assets/canvas-view.png)

## 🗂️ Repository Structure
- `CRM_Lead_Progression_Tracker.xlsx` — Complete workbook with formulas, formatting, and charts.
- `data/` — Anonymized CSV exports of the master leads, interaction logs, and team configuration.
- `assets/` — Dashboard and interactive Canvas previews.

## 🚀 How to Use
1. Download `CRM_Lead_Progression_Tracker.xlsx` and upload it to **Google Drive** (open with Google Sheets).
2. Customize your team members, pipeline stages, and SLA targets in the **`Team_Setup`** tab.
3. Add your leads to **`Cleaned_CRM_Leads`** and log calls or messages in **`Interactions_Log`**.
4. Use **`Progression_Tracker`** to search any lead and monitor follow-ups.

> **Privacy Notice:** All company names, contacts, phone numbers, and emails in this repository are 100% fictional sample data.
