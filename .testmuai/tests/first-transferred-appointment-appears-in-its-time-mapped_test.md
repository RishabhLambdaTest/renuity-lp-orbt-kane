---
assurance:
  id: t-59
  base: sha256:d5c43e7ce0e869c0d269e6d4ef2b04548d4d2635a3373730290ac251554ca454
---
# First transferred appointment appears in its time-mapped ORBT slot

> Open the existing LeadPerfection prospect and save the first Set appointment, transferring it to {{e2e_lead_market}} through individual procedure actions; confirm only that its APPOINTMENT HISTORY row shows the appointment date and time before inspecting the lead's transferred ORBT market, appointment day and time-mapped slot at least 3 minutes after saving for {{e2e_orbt_expected_state}}.

## Step 1

Open https://i417tst11.renuityhome.com/ in a browser and reach the LeadPerfection Contact Detail page /LeadDetail.html?CustID={{e2e_prospect_id}} for the existing prospect, signing in via Continue with Microsoft using {{login_user}} and {{login_password}} and answering No to Stay signed in if prompted.

## Step 2

On the Contact Detail page for prospect {{e2e_prospect_id}}, start the first lead with the plus icon titled Create New Lead.

## Step 3

On the existing-prospect duplicate-lead prompt shown before the LEAD / APPOINTMENT window, choose Yes.

## Step 4

Reach the LEAD / APPOINTMENT window for prospect {{e2e_prospect_id}} after accepting the duplicate prompt.

## Step 5

In that LEAD / APPOINTMENT window, fill Product {{e2e_product}}, Qty {{e2e_quantity}}, Sales Rep {{e2e_sales_rep}}, Source {{e2e_source}} and Sub-Source {{e2e_sub_source}}.

## Step 6

In that LEAD / APPOINTMENT window, use Transfer next to Market and select market code {{e2e_lead_market}}.

## Step 7

In that LEAD / APPOINTMENT window, fill Appointment date {{e2e_appt_date}} and time {{e2e_appt_time}}.

## Step 8

In that LEAD / APPOINTMENT window, select appointment status Set.

## Step 9

In the LEAD INFO panel header inside the appointment window, save this Set appointment with the round blue checkmark titled Save Info.

## Step 10 @verifies ac-175

On the saved appointment's APPOINTMENT HISTORY table in that window, locate the first appointment, then assert its row shows {{e2e_appt_date}} and {{e2e_appt_time}}.

## Step 11 @verifies ac-159, ac-160, ac-161

Open https://orbt.dev.renuityhome.com/availability in the browser, signing in with {{login_user}} and {{login_password}} and answering No to Stay signed in if prompted; review availability without opening Capacity or Access, then assert the page displays Slot Availability and this review has not opened the Capacity or Access pages.

## Step 12 @verifies ac-162, ac-163

On ORBT Slot Availability, review the page update information, then assert it shows an Updated time and says 'refreshes every 2 min'.

## Step 13 @verifies ac-164, ac-165

On ORBT Slot Availability, review the division buttons and Mad City markets, then assert the buttons display Mad City, West, East, Northeast, HomeOrg and Statewide and Mad City includes {{e2e_orbt_market}}.

## Step 14 @verifies ac-166, ac-167

On ORBT Slot Availability, inspect each displayed market day and its slots, then assert every displayed market day shows 7am, 12pm, 3pm and 6pm and each displayed slot shows a number of openings, Full, Over capacity or No advisor.

## Step 15 @verifies ac-182

At least 3 minutes after the first appointment was saved, inspect market {{e2e_lead_market}} and appointment day {{e2e_appt_date}} on https://orbt.dev.renuityhome.com/availability; select the slot mapped from {{e2e_appt_time}} (00:00–before 12:00 → 7am, 12:00–before 15:00 → 12pm, 15:00–before 18:00 → 3pm, 18:00–before 00:00 → 6pm), then assert that slot displays {{e2e_orbt_expected_state}}.
