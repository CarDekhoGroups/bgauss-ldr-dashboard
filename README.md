# BGauss CPS LDR Dashboard

Live: https://bgauss-ldr-dashboard.vercel.app (Vercel team cardekhogroups-projects). A copy of the Ampere LDR dashboard
for BGauss: same tabs, roles and Google sign-in (Firebase project bd-ldr-dashboards, users in `bgauss_users`).

Data is read live from Google Sheets each time the page opens:
- leads: the BGauss tab (gid 1550993047) of each monthly lead-master workbook, from Apr'26 - `BGAUSS_LEAD_MASTER_BY_MONTH`
- retails: the shared retail sheet, rows with Process = BGauss, joined on sourceLeadId = opty_id

Monthly chore: add the new month's lead-master workbook id to `BGAUSS_LEAD_MASTER_BY_MONTH`, then `vercel deploy --prod`.
Targets (Target vs Delivery tab) go in `TARGET_DATA`.
