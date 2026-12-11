---
assurance:
  id: t-66
  base: sha256:3590ed551639b9cad103290d804d288670956b026d5980dea661bdab59411530
---
# First transferred appointment appears in its time-mapped ORBT slot

> Open the existing LeadPerfection prospect and save the first Set appointment: fill all other fields, then Transfer Market to {{e2e_lead_market}} as the last action before Save Info, confirming the Market selection remains. Check only the APPOINTMENT HISTORY date/time row before inspecting the transferred ORBT market, appointment day and time-mapped slot at least 3 minutes after saving for {{e2e_orbt_expected_state}}.

## Step 1

Open https://i417tst11.renuityhome.com/ in a browser and reach the LeadPerfection Contact Detail page /LeadDetail.html?CustID={{e2e_prospect_id}} for the existing prospect, signing in via Continue with Microsoft using {{login_user}} and {{login_password}} and answering No to Stay signed in if prompted.

## Step 2

On the Contact Detail page for prospect {{e2e_prospect_id}}, start the first lead from the plus icon titled Create New Lead.

## Step 3

On the existing-prospect duplicate-lead prompt, choose Yes and reach the LEAD / APPOINTMENT window for prospect {{e2e_prospect_id}}.

## Step 4

In that LEAD / APPOINTMENT window, fill Product {{e2e_product}}, Qty {{e2e_quantity}}, Sales Rep {{e2e_sales_rep}}, Source {{e2e_source}} and Sub-Source {{e2e_sub_source}}.

## Step 5

In that LEAD / APPOINTMENT window, fill Appointment date {{e2e_appt_date}} and time {{e2e_appt_time}}.

## Step 6

In that LEAD / APPOINTMENT window, choose appointment status Set.

## Step 7

After filling every other appointment field and choosing Set, use Transfer beside Market to select {{e2e_lead_market}} as the last action before saving, and ensure that the Market list still shows {{e2e_lead_market}} selected.

## Step 8

In the LEAD INFO panel header inside that appointment window, save the first appointment with the round blue checkmark titled Save Info.

## Step 9 @verifies ac-175

On the saved appointment's APPOINTMENT HISTORY table in that window, locate the first appointment, then assert its row shows {{e2e_appt_date}} and {{e2e_appt_time}}.

## Step 10

Open https://orbt.dev.renuityhome.com/availability in the browser, signing in with {{login_user}} and {{login_password}} and answering No to Stay signed in if prompted; stay on Availability without opening Capacity or Access.

## Step 11 @verifies ac-161

On the ORBT Availability page, inspect its heading, then assert it displays Slot Availability.

## Step 12 @verifies ac-162, ac-163

On ORBT Slot Availability, review its update information, then assert it shows an Updated time and says 'refreshes every 2 min'.

## Step 13 @verifies ac-164, ac-184

On ORBT Slot Availability, inspect the division buttons and markets under {{e2e_orbt_division}}, then assert Mad City, West, East, Northeast, HomeOrg and Statewide are displayed and {{e2e_orbt_division}} includes {{e2e_orbt_market}}.

## Step 14 @verifies ac-166, ac-167

On ORBT Slot Availability, inspect every displayed market day and slot, then assert each day has 7am, 12pm, 3pm and 6pm and each slot shows a number of openings, Full, Over capacity or No advisor.

## Step 15 @verifies ac-182

At least 3 minutes after the first appointment was saved, inspect market {{e2e_lead_market}} and appointment day {{e2e_appt_date}} on https://orbt.dev.renuityhome.com/availability; select the slot mapped from {{e2e_appt_time}} (00:00–before 12:00 → 7am, 12:00–before 15:00 → 12pm, 15:00–before 18:00 → 3pm, 18:00–before 00:00 → 6pm), then assert that slot displays {{e2e_orbt_expected_state}}.
