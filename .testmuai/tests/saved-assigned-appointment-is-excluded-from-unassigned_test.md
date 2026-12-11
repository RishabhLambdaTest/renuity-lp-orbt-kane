---
assurance:
  id: t-68
  base: sha256:54da7ab0a3f182eb421002dbbe37e4ea109b3c62535f7c0341368b868333b67d
---
# Saved assigned appointment is excluded from Unassigned Appointments

> With the existing known assigned Set appointment for {{e2e_sales_rep}} at {{e2e_appt_time}} saved for {{e2e_lead_market}} on {{e2e_appt_date}}, refresh Sales > Assignment and confirm that particular appointment is not listed among Unassigned Appointments; do not infer the section is empty.

## Step 1

Open {{e2e_lp_url}} for LeadPerfection, sign in if prompted using Continue with Microsoft, {{login_user}} and {{login_password}}, and answer No to Stay signed in?; navigate to Sales > Assignment (Assignment.html).

## Step 2 @verifies ac-185, ac-186, ac-187, ac-188, ac-189, ac-190

On Sales > Assignment, inspect the Market selector, date box, Refresh button, Unassigned Appointments and Sales Rep / Assigned Appointments sections, then assert those controls and sections are present and each section has Morning, Afternoon, Late Afternoon and Evening columns.

## Step 3 @verifies ac-194

On Sales > Assignment, set Market to {{e2e_lead_market}} and the date box to {{e2e_appt_date}}, refresh, and inspect Unassigned Appointments for the previously saved Set appointment belonging to {{e2e_sales_rep}} at {{e2e_appt_time}}, then assert that particular appointment is absent from Unassigned Appointments.
