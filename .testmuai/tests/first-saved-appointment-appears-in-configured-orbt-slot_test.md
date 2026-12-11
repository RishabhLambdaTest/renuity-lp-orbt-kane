---
assurance:
  id: t-50
  base: sha256:acdd029774de9994980af8194caf73aa15953d2ef225b3425b83b5e251c31015
---
# First saved appointment appears in configured ORBT slot

> Save the first Set appointment for an existing LeadPerfection prospect, then after at least three minutes inspect the independently configured ORBT market, day and slot for its configured expected state.

## Step 1

Open https://i417tst11.renuityhome.com/ in a browser and reach the LeadPerfection prospect Contact Detail page for {{e2e_prospect_id}}, signing in with Continue with Microsoft, {{login_user}} and {{login_password}} and answering No to Stay signed in if prompted.

## Step 2

On the Contact Detail page for prospect {{e2e_prospect_id}}, create and save a Set lead appointment with Product {{e2e_product}}, Qty {{e2e_quantity}}, Sales Rep {{e2e_sales_rep}}, Source {{e2e_source}}, Sub-Source {{e2e_sub_source}}, Appointment date {{e2e_appt_date}} and time {{e2e_appt_time}}; choose Yes if the existing-lead confirmation appears.

## Step 3 @verifies ac-159, ac-160, ac-161, ac-162, ac-163, ac-164, ac-165, ac-166, ac-167

Open https://orbt.dev.renuityhome.com/availability in the browser, sign in with {{login_user}} and {{login_password}} and answer No to Stay signed in if prompted; review the division buttons and the Mad City market {{e2e_orbt_market}} without navigating to Capacity or Access, then assert the page is Slot Availability, shows Updated <time> and 'refreshes every 2 min', displays Mad City, West, East, Northeast, HomeOrg and Statewide, lists {{e2e_orbt_market}} under Mad City, shows 7am, 12pm, 3pm and 6pm on every displayed market day with each slot displaying a number of openings, Full, Over capacity or No advisor, and the session has not opened either Capacity or Access.

## Step 4 @verifies ac-168

At least 3 minutes after the first appointment was saved, inspect market {{e2e_orbt_market}}, day {{e2e_orbt_day}} and slot {{e2e_orbt_slot}} on https://orbt.dev.renuityhome.com/availability, then assert that slot displays {{e2e_orbt_expected_state}}.
