---
assurance:
  id: t-54
  base: sha256:5efeaa14c482588758cd81ab0cbcc299ddd271fbf0a5769475dc18663814b817
---
# First saved appointment appears in configured ORBT slot

> Open the existing LeadPerfection prospect; start Create New Lead, accept the duplicate prompt before the appointment window, fill Product, Qty, Sales Rep, Source, Sub-Source, appointment date and time, select Set, save via LEAD INFO Save Info, confirm the APPOINTMENT HISTORY row, then after at least three minutes inspect the independently configured ORBT market/day/slot for its expected state.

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

## Step 8 @verifies ac-173

On the saved appointment's APPOINTMENT HISTORY table in that window, confirm the row for {{e2e_appt_date}} and {{e2e_appt_time}} before leaving LeadPerfection, then assert the first appointment followed open existing prospect → Create New Lead → accept duplicate prompt → appointment window → fill Product/Qty/Sales Rep/Source/Sub-Source/date/time → Set → LEAD INFO Save Info → APPOINTMENT HISTORY row → ORBT, with the history row present before the ORBT review.

## Step 9 @verifies ac-159, ac-160, ac-161, ac-162, ac-163, ac-164, ac-165, ac-166, ac-167

Open https://orbt.dev.renuityhome.com/availability in the browser, sign in with {{login_user}} and {{login_password}} and answer No to Stay signed in if prompted; review the division buttons and the Mad City market {{e2e_orbt_market}} without navigating to Capacity or Access, then assert the page is Slot Availability, shows Updated <time> and 'refreshes every 2 min', displays Mad City, West, East, Northeast, HomeOrg and Statewide, lists {{e2e_orbt_market}} under Mad City, shows 7am, 12pm, 3pm and 6pm on every displayed market day with each slot displaying a number of openings, Full, Over capacity or No advisor, and the session has not opened either Capacity or Access.

## Step 10 @verifies ac-168

At least 3 minutes after the first appointment was saved, inspect market {{e2e_orbt_market}}, day {{e2e_orbt_day}} and slot {{e2e_orbt_slot}} on https://orbt.dev.renuityhome.com/availability, then assert that slot displays {{e2e_orbt_expected_state}}.
