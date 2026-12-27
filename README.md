# PGD CTQ Audit Management Dashboard 2027

Initial responsive UI prototype based on the supplied PGD CTQ dashboard screenshot.

## Publish
Repository Settings → Pages → Deploy from a branch → main → /(root) → Save.

## Current prototype features
- Dashboard layout: sidebar, KPI cards, coverage donut, monthly chart, lowest-line panel, issue trend panel, audit accumulation table.
- Audit Detail: add records, CSV import/export, delete with confirmation.
- Coverage Detail: dynamic QKPI category target calculation; unique audited models count.
- CPR/SCPR tracking: CSV import/export and separate configurable Received status.
- 2027 starts empty; browser prototype data is separate from historical 2026.

## Official calculation rules encoded
- Pooled pass rate = total YES / (total YES + total NG); N/A excluded.
- Pass-rate points: <60=0; >=60=1; >=65=2; >=70=3; >=75=4; >=80=5; >=85=6; >=90=7; >=95=8; >=98=9; 100=10.
- Coverage targets: 0–100 CPR/SCPR models = 60%; 100–200 = 50%; >200 = 30%; no CPR/SCPR models = 25% of total articles.
- Coverage points: <80=0; >=80=1; >=90=3; 100=5.

## Important limitations
This is a front-end prototype using browser localStorage. Records do NOT synchronize between users or devices. No admin authentication, author permissions, secure database, activity log or secure evidence upload is implemented. Do not use for confidential operational data yet.

Line-level coverage logic is intentionally pending the separate coverage-percentage screenshot. Model coverage and line records are displayed separately; no line-count formula is assumed.

Production backend should use Supabase Auth with admin-created users, roles (viewer/author/admin), Row Level Security, private object storage for evidence, and activity logs. Never place service_role credentials in browser code.

The original Excel source workbooks, training data, and future PPT template still need to be imported/implemented in the next phases.