---
assurance:
  id: t-60
  base: sha256:ff43c0aba09a68bf5387b8b22e071c21f53f6bdddb892385bdb2ceeacafdff1b
---
# Second transferred appointment displays Over capacity in its time-mapped ORBT slot

> After a first saved appointment, repeat the LeadPerfection procedure from Create New Lead with the same sales rep, appointment date and time and Transfer to {{e2e_lead_market}}; confirm only that the second APPOINTMENT HISTORY row shows the date and time before inspecting the same appointment-time-mapped ORBT slot in the transferred market at least 3 minutes after the second save for Over capacity.

## Step 1

Open https://i417tst11.renuityhome.com/ in a browser and reach the LeadPerfection Contact Detail page /LeadDetail.html?CustID={{e2e_prospect_id}} for the existing prospect, signing in via Continue with Microsoft using {{login_user}} and {{login_password}} and answering No to Stay signed in if prompted.

## Step 2

On the Contact Detail page for prospect {{e2e_prospect_id}}, start the first lead with the plus icon titled Create New Lead.

## Step 3

On the first lead's existing-prospect duplicate-lead prompt, choose Yes.

## Step 4

Reach the first LEAD / APPOINTMENT window for prospect {{e2e_prospect_id}}.

## Step 5

In the first appointment window, fill Product {{e2e_product}}, Qty {{e2e_quantity}}, Sales Rep {{e2e_sales_rep}}, Source {{e2e_source}} and Sub-Source {{e2e_sub_source}}.

## Step 6

In the first appointment window, use Transfer beside Market and select code {{e2e_lead_market}}.

## Step 7

In the first appointment window, fill Appointment date {{e2e_appt_date}} and time {{e2e_appt_time}}.

## Step 8

In the first appointment window, select status Set.

## Step 9

In the first appointment window's LEAD INFO panel header, save the first appointment with the round blue checkmark titled Save Info.

## Step 10

In the first saved appointment's APPOINTMENT HISTORY table, locate the row for {{e2e_appt_date}} and {{e2e_appt_time}} before starting the next lead.

## Step 11

On the same prospect's Contact Detail page, start the second lead from the plus icon titled Create New Lead.

## Step 12

On the second lead's duplicate-lead prompt, choose Yes.

## Step 13

Reach the second LEAD / APPOINTMENT window for prospect {{e2e_prospect_id}}.

## Step 14

In the second appointment window, fill Product {{e2e_product}}, Qty {{e2e_quantity}}, Sales Rep {{e2e_sales_rep}}, Source {{e2e_source}} and Sub-Source {{e2e_sub_source}}, keeping the same rep as the first appointment.

## Step 15

In the second appointment window, use Transfer beside Market and select code {{e2e_lead_market}}.

## Step 16

In the second appointment window, fill Appointment date {{e2e_appt_date}} and time {{e2e_appt_time}}, keeping the same date and time as the first appointment.

## Step 17

In the second appointment window, select status Set.

## Step 18

In the second appointment window's LEAD INFO panel header, save the second appointment with the round blue checkmark titled Save Info.

## Step 19 @verifies ac-176

On the second saved appointment's APPOINTMENT HISTORY table in that window, locate the second appointment, then assert its row shows {{e2e_appt_date}} and {{e2e_appt_time}}.

## Step 20 @verifies ac-159, ac-160, ac-161

Open https://orbt.dev.renuityhome.com/availability in the browser, signing in with {{login_user}} and {{login_password}} and answering No to Stay signed in if prompted; review availability without opening Capacity or Access, then assert the page displays Slot Availability and this review has not opened the Capacity or Access pages.

## Step 21 @verifies ac-162, ac-163

On ORBT Slot Availability, review the page update information, then assert it shows an Updated time and says 'refreshes every 2 min'.

## Step 22 @verifies ac-164, ac-165

On ORBT Slot Availability, review the division buttons and Mad City markets, then assert the buttons display Mad City, West, East, Northeast, HomeOrg and Statewide and Mad City includes {{e2e_orbt_market}}.

## Step 23 @verifies ac-166, ac-167

On ORBT Slot Availability, inspect each displayed market day and its slots, then assert every displayed market day shows 7am, 12pm, 3pm and 6pm and each displayed slot shows a number of openings, Full, Over capacity or No advisor.

## Step 24 @verifies ac-183

At least 3 minutes after saving the second appointment, inspect market {{e2e_lead_market}} and appointment day {{e2e_appt_date}} on https://orbt.dev.renuityhome.com/availability; select the same slot mapped from {{e2e_appt_time}} (00:00–before 12:00 → 7am, 12:00–before 15:00 → 12pm, 15:00–before 18:00 → 3pm, 18:00–before 00:00 → 6pm), then assert the slot displays Over capacity.
