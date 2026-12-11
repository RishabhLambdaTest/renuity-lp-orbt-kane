---
assurance:
  id: t-69
  base: sha256:30488308a7e8e07bb1efbbe06d890ef0b9d7f3e0f2a2b11479de65233e6672ff
---
# Saved Set appointment appears under its assigned sales rep

> With the existing Set appointment saved for {{e2e_sales_rep}} in {{e2e_lead_market}} on {{e2e_appt_date}} at {{e2e_appt_time}}, refresh Sales > Assignment for that market and date and inspect the assigned rep's appointment entry for its time and status without reassigning it.

## Step 1

Open {{e2e_lp_url}} for LeadPerfection, sign in if prompted using Continue with Microsoft, {{login_user}} and {{login_password}}, and answer No to Stay signed in?; navigate to Sales > Assignment (Assignment.html).

## Step 2 @verifies ac-185, ac-186, ac-187, ac-188, ac-189, ac-190

On Sales > Assignment, inspect the Market selector, date box, Refresh button, Unassigned Appointments and Sales Rep / Assigned Appointments sections, then assert those controls and sections are present and each section has Morning, Afternoon, Late Afternoon and Evening columns.

## Step 3 @verifies ac-191, ac-192, ac-193

On Sales > Assignment, select Market {{e2e_lead_market}} and date {{e2e_appt_date}}, refresh, and inspect the Sales Rep / Assigned Appointments section, then assert {{e2e_sales_rep}} is listed there and the appointment entry under that rep shows time {{e2e_appt_time}} and status Set.
