---
assurance:
  id: t-65
  base: sha256:b65ce9089f2a0c5616d0c7272c78e10173e499111d73ae291ba1b7559637cd9e
---
# Second transferred appointment displays Over capacity in its time-mapped ORBT slot

> After the first saved appointment, repeat LeadPerfection from Create New Lead with the same sales rep, appointment date and time; fill all other appointment fields, then Transfer Market to {{e2e_lead_market}} as the last action before Save Info, confirming the selection remains. Check only the second APPOINTMENT HISTORY date/time row before inspecting the time-mapped slot in that transferred ORBT market at least 3 minutes after the second save for Over capacity.

## Step 1

Open https://i417tst11.renuityhome.com/ in a browser and reach the LeadPerfection Contact Detail page /LeadDetail.html?CustID={{e2e_prospect_id}} for the existing prospect, signing in via Continue with Microsoft using {{login_user}} and {{login_password}} and answering No to Stay signed in if prompted.

## Step 2

On that prospect's Contact Detail page, start the first appointment from the Create New Lead plus icon.

## Step 3

On the first duplicate-lead prompt choose Yes to reach the first LEAD / APPOINTMENT window.

## Step 4

In the first LEAD / APPOINTMENT window, fill Product {{e2e_product}}, Qty {{e2e_quantity}}, Sales Rep {{e2e_sales_rep}}, Source {{e2e_source}} and Sub-Source {{e2e_sub_source}}.

## Step 5

In the first appointment window, fill Appointment date {{e2e_appt_date}} and time {{e2e_appt_time}}.

## Step 6

In the first appointment window, select appointment status Set.

## Step 7

After all other first-appointment fields are filled, use Transfer beside Market to select {{e2e_lead_market}} as the last action before saving, and ensure the Market list still shows it selected.

## Step 8

In the first appointment window's LEAD INFO panel header, save the first appointment using the round blue checkmark titled Save Info.

## Step 9

Return to the Contact Detail page for prospect {{e2e_prospect_id}} and start the second appointment from the Create New Lead plus icon.

## Step 10

On the second duplicate-lead prompt choose Yes to reach the second LEAD / APPOINTMENT window.

## Step 11

In the second LEAD / APPOINTMENT window, fill Product {{e2e_product}}, Qty {{e2e_quantity}}, Sales Rep {{e2e_sales_rep}}, Source {{e2e_source}} and Sub-Source {{e2e_sub_source}}, using the same sales rep as the first appointment.

## Step 12

In the second appointment window, fill Appointment date {{e2e_appt_date}} and time {{e2e_appt_time}}, using the same date and time as the first appointment.

## Step 13

In the second appointment window, select appointment status Set.

## Step 14

After all other second-appointment fields are filled, use Transfer beside Market to select {{e2e_lead_market}} as the last action before saving, and ensure the Market list still shows it selected.

## Step 15

In the second appointment window's LEAD INFO panel header, save the second appointment using the round blue checkmark titled Save Info.

## Step 16 @verifies ac-176

In the second saved appointment's APPOINTMENT HISTORY table, locate the second appointment, then assert its row shows {{e2e_appt_date}} and {{e2e_appt_time}}.

## Step 17

Open https://orbt.dev.renuityhome.com/availability in the browser, signing in with {{login_user}} and {{login_password}} and answering No to Stay signed in if prompted; stay on Availability without opening Capacity or Access.

## Step 18 @verifies ac-161

On the ORBT Availability page, inspect its heading, then assert it displays Slot Availability.

## Step 19 @verifies ac-162, ac-163

On ORBT Slot Availability, review its update information, then assert it shows an Updated time and says 'refreshes every 2 min'.

## Step 20 @verifies ac-164, ac-184

On ORBT Slot Availability, inspect the division buttons and markets under {{e2e_orbt_division}}, then assert Mad City, West, East, Northeast, HomeOrg and Statewide are displayed and {{e2e_orbt_division}} includes {{e2e_orbt_market}}.

## Step 21 @verifies ac-166, ac-167

On ORBT Slot Availability, inspect every displayed market day and slot, then assert each day has 7am, 12pm, 3pm and 6pm and each slot shows a number of openings, Full, Over capacity or No advisor.

## Step 22 @verifies ac-183

At least 3 minutes after saving the second appointment, inspect market {{e2e_lead_market}} and appointment day {{e2e_appt_date}} on https://orbt.dev.renuityhome.com/availability; select the same slot mapped from {{e2e_appt_time}} (00:00–before 12:00 → 7am, 12:00–before 15:00 → 12pm, 15:00–before 18:00 → 3pm, 18:00–before 00:00 → 6pm), then assert that slot displays Over capacity.
