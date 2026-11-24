# BGauss CPS LDR Dashboard

Live: https://bgauss-ldr-dashboard.vercel.app (Vercel team cardekhogroups-projects). Built from the Hero dashboard (the master format)
with `tools/make_brand.py bgauss` in the Hero repo: same 10 tabs, roles, admin panel and Google sign-in
(Firebase project bd-ldr-dashboards: `bgauss_users`, `bgauss_invited_emails`, `bgauss_presence`).
Do not edit index.html by hand - change the Hero page or the generator, rebuild, deploy.

Data is read live from Google Sheets each time the page opens:
- leads: the BGauss tab (gid 1550993047) of each monthly lead-master workbook, from Apr'26 - `BGAUSS_LEAD_MASTER_BY_MONTH`
- retails: the shared retail sheet, rows with Process = BGauss, joined on sourceLeadId = opty_id

Monthly chore: add the new month's workbook to WORKBOOKS in tools/make_brand.py (Hero repo), rebuild, deploy.
Targets (Target vs Delivery tab) go in HERO_TARGET_DATA via the generator.
