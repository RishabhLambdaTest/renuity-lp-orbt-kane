---
assurance:
  id: t-57
  base: sha256:83940cb811c9a7d81d1f84fdd77a6d9397868d22be588506d40995a39d0cf273
---
# First saved appointment appears in configured ORBT slot

> Open the existing LeadPerfection prospect and save the first Set appointment through individual procedure actions; confirm only that its APPOINTMENT HISTORY row shows the appointment date and time before inspecting the independently configured ORBT market/day/slot at least 3 minutes after saving for {{e2e_orbt_expected_state}}.

## Step 1

Open https://i417tst11.renuityhome.com/ in a browser and reach the LeadPerfection Contact Detail page /LeadDetail.html?CustID={{e2e_prospect_id}} for the existing prospect, signing in via Continue with Microsoft using {{login_user}} and {{login_password}} and answering No to Stay signed in if prompted.

## Step 2

On the Contact Detail page for prospect {{e2e_prospect_id}}, start the first lead with the plus icon titled Create New Lead.

## Step 3

On the existing-prospect duplicate-lead prompt shown before the LEAD / APPOINTMENT window, choose Yes.

## Step 4

Wait for the LEAD / APPOINTMENT window for prospect {{e2e_prospect_id}} to open after accepting the duplicate prompt.

## Step 5

In that LEAD / APPOINTMENT window, fill Product {{e2e_product}}, Qty {{e2e_quantity}}, Sales Rep {{e2e_sales_rep}}, Source {{e2e_source}}, Sub-Source {{e2e_sub_source}}, Appointment date {{e2e_appt_date}} and time {{e2e_appt_time}}.

## Step 6

In the LEAD / APPOINTMENT window for prospect {{e2e_prospect_id}}, select appointment status Set.

## Step 7

In the LEAD INFO panel header inside the appointment window, save this Set appointment with the round blue checkmark titled Save Info.

## Step 8 @verifies ac-175

On the saved appointment's APPOINTMENT HISTORY table in that window, locate the first appointment, then assert its row shows {{e2e_appt_date}} and {{e2e_appt_time}}.

## Step 9 @verifies ac-159, ac-160, ac-161

Open https://orbt.dev.renuityhome.com/availability in the browser, signing in with {{login_user}} and {{login_password}} and answering No to Stay signed in if prompted; review availability without opening Capacity or Access, then assert the page displays Slot Availability and this review has not opened the Capacity or Access pages.

## Step 10 @verifies ac-162, ac-163

On ORBT Slot Availability, review the page update information, then assert it shows an Updated time and says 'refreshes every 2 min'.

## Step 11 @verifies ac-164, ac-165

On ORBT Slot Availability, review the division buttons and Mad City markets, then assert the buttons display Mad City, West, East, Northeast, HomeOrg and Statewide and Mad City includes {{e2e_orbt_market}}.

## Step 12 @verifies ac-166, ac-167

On ORBT Slot Availability, inspect each displayed market day and its slots, then assert every displayed market day shows 7am, 12pm, 3pm and 6pm and each displayed slot shows a number of openings, Full, Over capacity or No advisor.

## Step 13 @verifies ac-168

At least 3 minutes after the first appointment was saved, inspect market {{e2e_orbt_market}}, day {{e2e_orbt_day}} and slot {{e2e_orbt_slot}} on https://orbt.dev.renuityhome.com/availability, then assert that slot displays {{e2e_orbt_expected_state}}.
